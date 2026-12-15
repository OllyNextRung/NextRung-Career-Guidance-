# NextRung-Career-Guidance-{
  "image": "mcr.microsoft.com/devcontainers/universal:2",
  "features": {}
}CREATE TABLE public.memberships (
  user_id uuid PRIMARY KEY REFERENCES public.profiles(id) ON DELETE CASCADE,
  plan text NOT NULL DEFAULT 'free' CHECK (plan IN ('free', 'premium', 'professional')),
  status text NOT NULL DEFAULT 'free' CHECK (status IN ('free', 'incomplete', 'incomplete_expired', 'trialing', 'active', 'past_due', 'canceled', 'unpaid', 'paused')),
  stripe_customer_id text UNIQUE,
  stripe_subscription_id text UNIQUE,
  current_period_end timestamptz,
  cancel_at_period_end boolean NOT NULL DEFAULT false,
  updated_at timestamptz NOT NULL DEFAULT now()
);

REVOKE ALL ON public.memberships FROM PUBLIC, anon, authenticated;
GRANT SELECT ON public.memberships TO authenticated;
GRANT ALL ON public.memberships TO service_role;

ALTER TABLE public.memberships ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Members can read their own membership"
ON public.memberships FOR SELECT TO authenticated
USING (user_id = (select auth.uid()));

CREATE INDEX memberships_stripe_customer_id_idx ON public.memberships (stripe_customer_id);
CREATE INDEX memberships_stripe_subscription_id_idx ON public.memberships (stripe_subscription_id);

CREATE TABLE public.checkout_requests (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
  plan text NOT NULL CHECK (plan IN ('premium', 'professional')),
  idempotency_key uuid NOT NULL UNIQUE,
  request_payload jsonb NOT NULL CHECK (jsonb_typeof(request_payload) = 'object'),
  stripe_session_id text UNIQUE,
  checkout_url text,
  status text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'complete', 'failed')),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

REVOKE ALL ON public.checkout_requests FROM PUBLIC, anon, authenticated;
GRANT ALL ON public.checkout_requests TO service_role;

ALTER TABLE public.checkout_requests ENABLE ROW LEVEL SECURITY;

CREATE INDEX checkout_requests_user_id_idx ON public.checkout_requests (user_id, created_at DESC);

CREATE TABLE public.stripe_events (
  id text PRIMARY KEY,
  processed_at timestamptz NOT NULL DEFAULT now()
);

REVOKE ALL ON public.stripe_events FROM PUBLIC, anon, authenticated;
GRANT ALL ON public.stripe_events TO service_role;

ALTER TABLE public.stripe_events ENABLE ROW LEVEL SECURITY;

CREATE OR REPLACE FUNCTION public.process_stripe_membership_event(
  p_event_id text,
  p_user_id uuid,
  p_stripe_customer_id text,
  p_stripe_subscription_id text,
  p_plan text,
  p_status text,
  p_current_period_end timestamptz,
  p_cancel_at_period_end boolean,
  p_checkout_request_id uuid DEFAULT NULL,
  p_checkout_session_id text DEFAULT NULL
)
RETURNS void
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = public
AS $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM public.profiles WHERE id = p_user_id) THEN
    RAISE EXCEPTION 'Member profile is not ready';
  END IF;

  INSERT INTO public.stripe_events (id) VALUES (p_event_id) ON CONFLICT (id) DO NOTHING;

  INSERT INTO public.memberships (
    user_id,
    plan,
    status,
    stripe_customer_id,
    stripe_subscription_id,
    current_period_end,
    cancel_at_period_end,
    updated_at
  ) VALUES (
    p_user_id,
    p_plan,
    p_status,
    p_stripe_customer_id,
    p_stripe_subscription_id,
    p_current_period_end,
    p_cancel_at_period_end,
    now()
  )
  ON CONFLICT (user_id) DO UPDATE SET
    plan = EXCLUDED.plan,
    status = EXCLUDED.status,
    stripe_customer_id = EXCLUDED.stripe_customer_id,
    stripe_subscription_id = EXCLUDED.stripe_subscription_id,
    current_period_end = EXCLUDED.current_period_end,
    cancel_at_period_end = EXCLUDED.cancel_at_period_end,
    updated_at = now();

  IF p_checkout_request_id IS NOT NULL THEN
    UPDATE public.checkout_requests
    SET status = 'complete',
        stripe_session_id = p_checkout_session_id,
        updated_at = now()
    WHERE id = p_checkout_request_id
      AND user_id = p_user_id
      AND plan = p_plan
      AND (stripe_session_id IS NULL OR stripe_session_id = p_checkout_session_id);

    IF NOT FOUND THEN
      RAISE EXCEPTION 'Checkout request is not ready or does not match';
    END IF;
  END IF;
END;
$$;

REVOKE ALL ON FUNCTION public.process_stripe_membership_event(text, uuid, text, text, text, text, timestamptz, boolean, uuid, text) FROM PUBLIC, anon, authenticated;
GRANT EXECUTE ON FUNCTION public.process_stripe_membership_event(text, uuid, text, text, text, text, timestamptz, boolean, uuid, text) TO service_role; {
  "id": "885be9d5-6708-47df-bc55-c0faeee963be",
  "prevId": "befbb02b-186e-4fa9-b8e1-359fa3f82eb1",
  "version": "7",
  "dialect": "postgresql",
  "tables": {},
  "enums": {},
  "schemas": {},
  "views": {},
  "sequences": {},
  "roles": {},
  "policies": {},
  "_meta": {
    "columns": {},
    "schemas": {},
    "tables": {}
  }
}
import { useNavigate } from "@tanstack/react-router";
import { useServerFn } from "@tanstack/react-start";
import { ArrowRight } from "lucide-react";
import { useState } from "react";
import { toast } from "sonner";
import { useAuth } from "@/hooks/use-auth";
import { createStripeCheckout } from "@/lib/stripe.functions";
import type { PaidPlan } from "@/lib/membership";

export function CheckoutButton({ plan, children, className = "" }: { plan: PaidPlan; children: React.ReactNode; className?: string }) {
  const { user } = useAuth();
  const navigate = useNavigate();
  const createCheckout = useServerFn(createStripeCheckout);
  const [loading, setLoading] = useState(false);

  async function startCheckout() {
    if (!user) {
      await navigate({ to: "/auth", search: { redirect: "/#membership" } });
      return;
    }
    setLoading(true);
    try {
      const result = await createCheckout({ data: { plan, requestKey: crypto.randomUUID() } });
      window.location.assign(result.url);
    } catch (error) {
      toast.error(error instanceof Error ? error.message : "Checkout could not be opened");
      setLoading(false);
    }
  }

  return (
    <button type="button" disabled={loading} onClick={() => void startCheckout()} className={className}>
      {loading ? "Opening secure checkout…" : children}
      {!loading && <ArrowRight className="h-4 w-4" aria-hidden="true" />}
    </button>
  );
}
import type { QueryClient } from "@tanstack/react-query";
import { useRouter } from "@tanstack/react-router";
import type { User } from "@supabase/supabase-js";
import { createContext, useContext, useEffect, useState, type ReactNode } from "react";
import { supabase } from "@/integrations/supabase/client";

type AuthContextValue = {
  user: User | null;
  loading: boolean;
};

const AuthContext = createContext<AuthContextValue | null>(null);

export function AuthProvider({ children, queryClient }: { children: ReactNode; queryClient: QueryClient }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const router = useRouter();

  useEffect(() => {
    let active = true;
    void supabase.auth.getUser().then(({ data }) => {
      if (!active) return;
      setUser(data.user);
      setLoading(false);
    });

    const { data } = supabase.auth.onAuthStateChange((event, session) => {
      if (event !== "SIGNED_IN" && event !== "SIGNED_OUT" && event !== "USER_UPDATED") return;
      setUser(session?.user ?? null);
      setLoading(false);
      void router.invalidate();
      if (event !== "SIGNED_OUT") void queryClient.invalidateQueries();
    });

    return () => {
      active = false;
      data.subscription.unsubscribe();
    };
  }, [queryClient, router]);

  return <AuthContext.Provider value={{ user, loading }}>{children}</AuthContext.Provider>;
}

export function useAuth(): AuthContextValue {
  const value = useContext(AuthContext);
  if (!value) throw new Error("useAuth must be used inside AuthProvider");
  return value;
}
import { z } from "zod";

const fieldIds = ["tech", "health", "trades", "business", "creative", "people", "logistics"] as const;
const skills = ["problem", "hands", "people", "numbers", "creative", "organize", "computers", "care"] as const;

export const assessmentAnswersSchema = z.object({
  education: z.enum(["high-school", "some-college", "associate", "bachelor", "graduate", "other"]).nullable(),
  level: z.enum(["none", "some", "experienced"]).nullable(),
  interests: z.array(z.enum(fieldIds)).max(7),
  skills: z.array(z.enum(skills)).max(8),
  salary: z.enum(["under-40", "40-60", "60-80", "80-100", "100-plus", "unsure"]).nullable(),
  environment: z.enum(["remote", "office", "hybrid", "field", "open"]).nullable(),
  certification: z.enum(["free", "100", "500", "any", "none"]).nullable(),
  balance: z.enum(["predictable", "flexible", "growth", "unsure"]).nullable(),
});

export type Answers = z.infer<typeof assessmentAnswersSchema>;

export const EMPTY_ANSWERS: Answers = {
  education: null,
  level: null,
  interests: [],
  skills: [],
  salary: null,
  environment: null,
  certification: null,
  balance: null,
};

export const assessmentResultSchema = z.object({
  fieldIds: z.array(z.enum(fieldIds)).min(1).max(3),
  rung: z.number().int().min(0).max(2),
});

export type AssessmentResult = z.infer<typeof assessmentResultSchema>;
import { createServerFn } from "@tanstack/react-start";
import { z } from "zod";
import { requireSupabaseAuth } from "@/integrations/supabase/auth-middleware";
import { assessmentAnswersSchema, assessmentResultSchema } from "./assessment";
import { hasPaidAccess } from "./membership";

const preferencesSchema = z.object({
  salaryGoal: z.string().max(40),
  workEnvironment: z.string().max(40),
  workLifeBalance: z.string().max(40),
});

export const getMemberDashboard = createServerFn({ method: "GET" })
  .middleware([requireSupabaseAuth])
  .handler(async ({ context }) => {
    const [profileResult, membershipResult, assessmentsResult] = await Promise.all([
      context.supabase.from("profiles").select("id, display_name, career_preferences").eq("id", context.userId).maybeSingle(),
      context.supabase.from("memberships").select("plan, status, current_period_end, stripe_customer_id, stripe_subscription_id, cancel_at_period_end").eq("user_id", context.userId).maybeSingle(),
      context.supabase.from("assessments").select("id, answers, results, created_at").eq("user_id", context.userId).order("created_at", { ascending: false }).limit(20),
    ]);

    if (profileResult.error) throw new Error("Could not load your profile");
    if (membershipResult.error) throw new Error("Could not load your membership");
    if (assessmentsResult.error) throw new Error("Could not load your saved assessments");

    return {
      profile: profileResult.data,
      membership: membershipResult.data,
      assessments: assessmentsResult.data,
    };
  });

export const saveMemberProfile = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator(z.object({ displayName: z.string().trim().min(1).max(120), preferences: preferencesSchema }))
  .handler(async ({ data, context }) => {
    const { error } = await context.supabase.from("profiles").upsert({
      id: context.userId,
      display_name: data.displayName,
      career_preferences: data.preferences,
    });
    if (error) throw new Error("Could not save your profile");
    return { saved: true };
  });

export const saveMemberAssessment = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator(z.object({ answers: assessmentAnswersSchema, results: assessmentResultSchema }))
  .handler(async ({ data, context }) => {
    const { data: saved, error } = await context.supabase
      .from("assessments")
      .insert({ user_id: context.userId, answers: data.answers, results: data.results })
      .select("id")
      .single();
    if (error) throw new Error("Could not save your assessment");
    return { id: saved.id };
  });

export const getMemberResources = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator(z.object({
    fieldIds: z.array(z.enum(["tech", "health", "trades", "business", "creative", "people", "logistics"])).min(1).max(3),
    budget: z.enum(["free", "100", "500", "any"]),
  }))
  .handler(async ({ data, context }) => {
    const { data: membership, error } = await context.supabase
      .from("memberships")
      .select("plan, status, current_period_end")
      .eq("user_id", context.userId)
      .maybeSingle();

    if (error) throw new Error("Could not verify your membership");
    if (!hasPaidAccess(membership)) return { unlocked: false as const, plan: "free" as const };

    const { CERTS_BY_FIELD, GENERAL_RESOURCES, PROFESSIONAL_RESOURCES } = await import("./resources.server");
    const { certsForBudget } = await import("./resources");
    return {
      unlocked: true as const,
      plan: membership.plan,
      fields: data.fieldIds.map((fieldId) => ({
        fieldId,
        certs: certsForBudget(CERTS_BY_FIELD[fieldId], data.budget),
      })),
      general: GENERAL_RESOURCES,
      professional: membership.plan === "professional" ? PROFESSIONAL_RESOURCES : [],
    };
  });
import type { FieldId } from "./careers";
import type { Cert, ResourceLink } from "./resources";

export const CERTS_BY_FIELD: Record<FieldId, Cert[]> = {
  tech: [
    { name: "Responsive Web Design & JavaScript", provider: "freeCodeCamp", cost: 0, costLabel: "Free", url: "https://www.freecodecamp.org/learn", time: "300 hrs each" },
    { name: "Intro to Cybersecurity & Networking", provider: "Cisco Networking Academy", cost: 0, costLabel: "Free", url: "https://www.netacad.com/courses", time: "6–70 hrs" },
    { name: "Azure & Microsoft 365 learning paths", provider: "Microsoft Learn", cost: 0, costLabel: "Free to learn", url: "https://learn.microsoft.com/training/", time: "Self-paced" },
    { name: "AWS Cloud Practitioner Essentials", provider: "AWS Skill Builder", cost: 0, costLabel: "Free course", url: "https://skillbuilder.aws/", time: "6 hrs" },
    { name: "Google IT Support Certificate", provider: "Google / Coursera", cost: 49, costLabel: "~$49/mo · financial aid available", url: "https://grow.google/certificates/it-support/", time: "3–6 months" },
    { name: "CompTIA A+", provider: "CompTIA", cost: 500, costLabel: "~$250 per exam (2 exams)", url: "https://www.comptia.org/certifications/a", time: "2–4 months" },
  ],
  health: [
    { name: "CPR / First Aid / BLS", provider: "American Red Cross", cost: 100, costLabel: "~$40–$110", url: "https://www.redcross.org/take-a-class", time: "1 day" },
    { name: "Medical Terminology (free course)", provider: "Alison", cost: 0, costLabel: "Free", url: "https://alison.com/tag/medical-terminology", time: "3–4 hrs" },
    { name: "Free CNA training (employer-paid)", provider: "CareerOneStop finder", cost: 0, costLabel: "Often free via nursing homes", url: "https://www.careeronestop.org/FindTraining/find-training.aspx", time: "4–12 weeks" },
    { name: "Pharmacy Technician (CPhT)", provider: "PTCB", cost: 129, costLabel: "$129 exam", url: "https://www.ptcb.org/credentials/certified-pharmacy-technician", time: "2–6 months" },
    { name: "Phlebotomy / Medical Assistant (CPT, CCMA)", provider: "NHA", cost: 160, costLabel: "~$125–$160 exam", url: "https://www.nhanow.com/certifications", time: "2–6 months" },
  ],
  trades: [
    { name: "Find a paid apprenticeship", provider: "Apprenticeship.gov", cost: 0, costLabel: "Free — you get paid", url: "https://www.apprenticeship.gov/apprenticeship-job-finder", time: "2–5 years" },
    { name: "OSHA 10 Construction Safety", provider: "OSHA-authorized trainers", cost: 89, costLabel: "~$60–$89", url: "https://www.osha.gov/training/outreach", time: "10 hrs" },
    { name: "EPA 608 (HVAC refrigerant)", provider: "ESCO / Mainstream", cost: 50, costLabel: "~$25–$50", url: "https://www.epa.gov/section608/section-608-technician-certification", time: "1–2 weeks study" },
    { name: "NCCER Core Curriculum", provider: "NCCER", cost: 500, costLabel: "Varies; often free at job corps / community programs", url: "https://www.nccer.org/", time: "~75 hrs" },
    { name: "Job Corps (free training + housing, ages 16–24)", provider: "U.S. Dept. of Labor", cost: 0, costLabel: "Free", url: "https://www.jobcorps.gov/", time: "8 months–2 years" },
  ],
  business: [
    { name: "Inbound Marketing, Sales & more", provider: "HubSpot Academy", cost: 0, costLabel: "Free with certificate", url: "https://academy.hubspot.com/courses", time: "2–8 hrs" },
    { name: "Google Analytics & Ads certifications", provider: "Google Skillshop", cost: 0, costLabel: "Free", url: "https://skillshop.withgoogle.com/", time: "3–6 hrs" },
    { name: "Excel & finance basics", provider: "Khan Academy / GCFGlobal", cost: 0, costLabel: "Free", url: "https://edu.gcfglobal.org/en/excel/", time: "Self-paced" },
    { name: "Google Project Management Certificate", provider: "Google / Coursera", cost: 49, costLabel: "~$49/mo · financial aid available", url: "https://grow.google/certificates/project-management/", time: "3–6 months" },
    { name: "CAPM (entry project management)", provider: "PMI", cost: 300, costLabel: "$225–$300 exam", url: "https://www.pmi.org/certifications/certified-associate-capm", time: "2–3 months" },
  ],
  creative: [
    { name: "Canva Design School", provider: "Canva", cost: 0, costLabel: "Free", url: "https://www.canva.com/designschool/", time: "Self-paced" },
    { name: "Figma learning resources", provider: "Figma", cost: 0, costLabel: "Free", url: "https://help.figma.com/hc/en-us/categories/360002051613", time: "Self-paced" },
    { name: "Graphic & UX design courses", provider: "Alison", cost: 0, costLabel: "Free", url: "https://alison.com/courses/design", time: "Varies" },
    { name: "Google UX Design Certificate", provider: "Google / Coursera", cost: 49, costLabel: "~$49/mo · financial aid available", url: "https://grow.google/certificates/ux-design/", time: "3–6 months" },
    { name: "Adobe Certified Professional", provider: "Adobe / Certiport", cost: 100, costLabel: "~$80–$100 exam", url: "https://certiport.pearsonvue.com/Certifications/Adobe/Certified-Professional/Overview", time: "1–2 months" },
  ],
  people: [
    { name: "Child Development Associate (CDA)", provider: "Council for Professional Recognition", cost: 425, costLabel: "$425 (scholarships common)", url: "https://www.cdacouncil.org/en/", time: "3–6 months" },
    { name: "Mental Health First Aid", provider: "National Council", cost: 0, costLabel: "Often free via local agencies", url: "https://www.mentalhealthfirstaid.org/take-a-course/", time: "1 day" },
    { name: "Teaching & psychology courses", provider: "edX (audit free)", cost: 0, costLabel: "Free to audit", url: "https://www.edx.org/learn/education", time: "Varies" },
    { name: "Alternative teacher certification info", provider: "Teach.org", cost: 0, costLabel: "Free guide", url: "https://www.teach.org/", time: "Guide" },
  ],
  logistics: [
    { name: "Supply chain courses", provider: "edX / MIT (audit free)", cost: 0, costLabel: "Free to audit", url: "https://www.edx.org/learn/supply-chain-management", time: "Varies" },
    { name: "Forklift Operator (OSHA)", provider: "Local trainers / employers", cost: 100, costLabel: "~$50–$100, often employer-paid", url: "https://www.osha.gov/powered-industrial-trucks/training", time: "1 day" },
    { name: "Company-sponsored CDL training", provider: "CareerOneStop finder", cost: 0, costLabel: "Often free with work agreement", url: "https://www.careeronestop.org/FindTraining/find-training.aspx", time: "3–7 weeks" },
    { name: "CLTD / CSCP", provider: "ASCM (APICS)", cost: 1500, costLabel: "$1,000+ (employer-sponsored)", url: "https://www.ascm.org/learning-development/certifications-credentials/", time: "4–6 months" },
  ],
};

export const GENERAL_RESOURCES: ResourceLink[] = [
  { name: "CareerOneStop — free career tools & local training", url: "https://www.careeronestop.org/" },
  { name: "American Job Center near you (free WIOA training funds)", url: "https://www.careeronestop.org/LocalHelp/AmericanJobCenters/find-american-job-centers.aspx" },
  { name: "O*NET Interest Profiler", url: "https://www.mynextmove.org/explore/ip" },
  { name: "Coursera financial aid", url: "https://www.coursera.support/s/article/209819033-Apply-for-Financial-Aid-or-a-Scholarship" },
  { name: "LinkedIn Learning — check whether your public library offers free access", url: "https://www.linkedin.com/learning/" },
];

export const PROFESSIONAL_RESOURCES: ResourceLink[] = [
  { name: "Occupational Outlook Handbook — long-term role and industry research", url: "https://www.bls.gov/ooh/" },
  { name: "O*NET OnLine — compare skills, tasks, and related occupations", url: "https://www.onetonline.org/" },
  { name: "CareerOneStop Skills Matcher — plan a longer-term career transition", url: "https://www.careeronestop.org/Toolkit/Skills/skills-matcher.aspx" },
];
import type { Budget } from "./careers";

export interface Cert {
  name: string;
  provider: string;
  cost: number;
  costLabel: string;
  url: string;
  time: string;
}

export interface ResourceLink {
  name: string;
  url: string;
}

export const budgetMax = (budget: Budget): number =>
  budget === "free" ? 0 : budget === "100" ? 100 : budget === "500" ? 500 : Infinity;

export function certsForBudget(certs: Cert[], budget: Budget): Cert[] {
  const max = budgetMax(budget);
  return certs.filter((cert) => cert.cost <= max).sort((a, b) => a.cost - b.cost);
}
import { createServerFn } from "@tanstack/react-start";
import { getRequestUrl } from "@tanstack/react-start/server";
import { z } from "zod";
import { requireSupabaseAuth } from "@/integrations/supabase/auth-middleware";
import { STRIPE_PRICE_IDS } from "./membership";

const checkoutInput = z.object({
  plan: z.enum(["premium", "professional"]),
  requestKey: z.string().uuid(),
});

type CheckoutRequestRow = {
  id: string;
  user_id: string;
  plan: "premium" | "professional";
  request_payload: Record<string, unknown>;
  stripe_session_id: string | null;
  checkout_url: string | null;
  status: "pending" | "complete" | "failed";
};

export const createStripeCheckout = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .inputValidator(checkoutInput)
  .handler(async ({ data, context }) => {
    const secretKey = process.env["STRIPE_SECRET_KEY"];
    if (!secretKey) throw new Error("Stripe is not configured");
    const { supabaseAdmin } = await import("@/integrations/supabase/client.server");
    const { stripeRequest } = await import("./stripe.server");

    const existingResult = await supabaseAdmin
      .from("checkout_requests")
      .select("id, user_id, plan, request_payload, stripe_session_id, checkout_url, status")
      .eq("idempotency_key", data.requestKey)
      .maybeSingle();
    if (existingResult.error) throw new Error("Could not prepare checkout");
    if (existingResult.data && existingResult.data.user_id !== context.userId) throw new Error("Checkout request does not belong to you");

    let request = existingResult.data as CheckoutRequestRow | null;
    if (request?.checkout_url) return { url: request.checkout_url };

    if (!request) {
      const inserted = await supabaseAdmin
        .from("checkout_requests")
        .insert({ user_id: context.userId, plan: data.plan, idempotency_key: data.requestKey, request_payload: { plan: data.plan } })
        .select("id, user_id, plan, request_payload, stripe_session_id, checkout_url, status")
        .single();
      if (inserted.error) throw new Error("Could not prepare checkout");
      request = inserted.data as CheckoutRequestRow;
    }

    const membershipResult = await context.supabase
      .from("memberships")
      .select("stripe_customer_id")
      .eq("user_id", context.userId)
      .maybeSingle();
    if (membershipResult.error) throw new Error("Could not verify your membership");

    let payload = request.request_payload;
    if (typeof payload.success_url !== "string") {
      const origin = new URL(getRequestUrl()).origin;
      const email = typeof context.claims.email === "string" ? context.claims.email : undefined;
      payload = {
        mode: "subscription",
        line_items: [{ price: STRIPE_PRICE_IDS[request.plan], quantity: 1 }],
        success_url: `${origin}/dashboard?checkout=success&session_id={CHECKOUT_SESSION_ID}`,
        cancel_url: `${origin}/?checkout=cancelled#membership`,
        ui_mode: "hosted_page",
        client_reference_id: context.userId,
        ...(membershipResult.data?.stripe_customer_id
          ? { customer: membershipResult.data.stripe_customer_id }
          : email ? { customer_email: email } : {}),
        metadata: { user_id: context.userId, plan: request.plan, checkout_request_id: request.id },
        subscription_data: { metadata: { user_id: context.userId, plan: request.plan, checkout_request_id: request.id } },
      };
      const savedPayload = await supabaseAdmin.from("checkout_requests").update({ request_payload: payload, updated_at: new Date().toISOString() }).eq("id", request.id);
      if (savedPayload.error) throw new Error("Could not save checkout details");
    }

    try {
      const session = await stripeRequest<Record<string, unknown>>(secretKey, "/checkout/sessions", {
        method: "POST",
        body: payload,
        idempotencyKey: data.requestKey,
      });
      if (typeof session.id !== "string" || typeof session.url !== "string" || !session.url.startsWith("https://checkout.stripe.com/")) {
        throw new Error("Stripe did not return a valid checkout page");
      }
      await supabaseAdmin
        .from("checkout_requests")
        .update({ stripe_session_id: session.id, checkout_url: session.url, status: "pending", updated_at: new Date().toISOString() })
        .eq("id", request.id)
        .neq("status", "complete");
      return { url: session.url };
    } catch (error) {
      console.error("Stripe checkout failed", error);
      await supabaseAdmin.from("checkout_requests").update({ status: "failed", updated_at: new Date().toISOString() }).eq("id", request.id).neq("status", "complete");
      throw new Error("Stripe checkout could not be opened. Please try again.");
    }
  });

export const createStripePortalSession = createServerFn({ method: "POST" })
  .middleware([requireSupabaseAuth])
  .handler(async ({ context }) => {
    const secretKey = process.env["STRIPE_SECRET_KEY"];
    if (!secretKey) throw new Error("Stripe is not configured");
    const { data: membership, error } = await context.supabase
      .from("memberships")
      .select("stripe_customer_id")
      .eq("user_id", context.userId)
      .maybeSingle();
    if (error || !membership?.stripe_customer_id) throw new Error("No Stripe billing account is available yet");

    const { stripeRequest } = await import("./stripe.server");
    const origin = new URL(getRequestUrl()).origin;
    try {
      const session = await stripeRequest<Record<string, unknown>>(secretKey, "/billing_portal/sessions", {
        method: "POST",
        body: { customer: membership.stripe_customer_id, return_url: `${origin}/dashboard` },
        idempotencyKey: crypto.randomUUID(),
      });
      if (typeof session.url !== "string" || !session.url.startsWith("https://billing.stripe.com/")) throw new Error("Invalid portal URL");
      return { url: session.url };
    } catch (error) {
      console.error("Stripe portal failed", error);
      throw new Error("The billing portal could not be opened. Please try again.");
    }
  });
import { MEMBERSHIP_PRICES, planForStripePrice, type MembershipPlan, type PaidPlan } from "./membership";

export type StripeObject = Record<string, unknown>;

function appendFormValue(params: URLSearchParams, key: string, value: unknown) {
  if (value === undefined || value === null) return;
  if (Array.isArray(value)) {
    value.forEach((item, index) => appendFormValue(params, `${key}[${index}]`, item));
    return;
  }
  if (typeof value === "object") {
    for (const [childKey, childValue] of Object.entries(value)) appendFormValue(params, `${key}[${childKey}]`, childValue);
    return;
  }
  params.append(key, String(value));
}

export async function stripeRequest<T>(
  secretKey: string,
  path: string,
  options: { method?: "GET" | "POST"; body?: Record<string, unknown>; idempotencyKey?: string } = {},
): Promise<T> {
  const params = new URLSearchParams();
  if (options.body) appendFormValue(params, "", options.body);
  const cleanParams = new URLSearchParams();
  for (const [key, value] of params) cleanParams.append(key.slice(1), value);

  const headers: Record<string, string> = { Authorization: `Bearer ${secretKey}` };
  if (options.idempotencyKey) headers["Idempotency-Key"] = options.idempotencyKey;
  if (options.method === "POST") headers["Content-Type"] = "application/x-www-form-urlencoded";

  const response = await fetch(`https://api.stripe.com/v1${path}`, {
    method: options.method ?? "GET",
    headers,
    body: options.method === "POST" ? cleanParams : undefined,
  });
  const payload = await response.json() as StripeObject;
  if (!response.ok) {
    const providerError = payload.error as { message?: string } | undefined;
    throw new Error(providerError?.message ?? `Stripe request failed with status ${response.status}`);
  }
  return payload as T;
}

function constantTimeEqual(a: string, b: string): boolean {
  if (a.length !== b.length) return false;
  let difference = 0;
  for (let index = 0; index < a.length; index += 1) difference |= a.charCodeAt(index) ^ b.charCodeAt(index);
  return difference === 0;
}

export async function verifyStripeSignature(rawBody: string, signatureHeader: string, secret: string, nowSeconds = Math.floor(Date.now() / 1000)): Promise<boolean> {
  const parts = signatureHeader.split(",").map((part) => part.split("="));
  const timestamp = parts.find(([key]) => key === "t")?.[1];
  const signatures = parts.filter(([key]) => key === "v1").map(([, value]) => value);
  if (!timestamp || signatures.length === 0 || Math.abs(nowSeconds - Number(timestamp)) > 300) return false;

  const key = await crypto.subtle.importKey("raw", new TextEncoder().encode(secret), { name: "HMAC", hash: "SHA-256" }, false, ["sign"]);
  const signature = await crypto.subtle.sign("HMAC", key, new TextEncoder().encode(`${timestamp}.${rawBody}`));
  const expected = Array.from(new Uint8Array(signature), (byte) => byte.toString(16).padStart(2, "0")).join("");
  return signatures.some((candidate) => constantTimeEqual(expected, candidate));
}

export function subscriptionDetails(subscription: StripeObject): {
  userId: string;
  customerId: string;
  subscriptionId: string;
  plan: PaidPlan;
  status: string;
  currentPeriodEnd: string | null;
  cancelAtPeriodEnd: boolean;
  unitAmount: number;
} {
  const metadata = subscription.metadata as Record<string, string> | undefined;
  const items = subscription.items as { data?: Array<Record<string, unknown>> } | undefined;
  const item = items?.data?.[0];
  const price = item?.price as Record<string, unknown> | undefined;
  const priceId = typeof price?.id === "string" ? price.id : "";
  const plan = planForStripePrice(priceId);
  const recurring = price?.recurring as Record<string, unknown> | undefined;
  const unitAmount = typeof price?.unit_amount === "number" ? price.unit_amount : -1;

  if (!metadata?.user_id || !plan || unitAmount !== Math.round(MEMBERSHIP_PRICES[plan] * 100) || price?.currency !== "usd" || recurring?.interval !== "month") {
    throw new Error("Stripe subscription does not match a NextRung membership price");
  }

  const periodSeconds = typeof subscription.current_period_end === "number"
    ? subscription.current_period_end
    : typeof item?.current_period_end === "number" ? item.current_period_end : null;
  const customerId = typeof subscription.customer === "string" ? subscription.customer : "";
  const subscriptionId = typeof subscription.id === "string" ? subscription.id : "";
  const status = typeof subscription.status === "string" ? subscription.status : "";
  if (!customerId || !subscriptionId || !status) throw new Error("Stripe subscription is missing required identifiers");

  return {
    userId: metadata.user_id,
    customerId,
    subscriptionId,
    plan,
    status,
    currentPeriodEnd: periodSeconds ? new Date(periodSeconds * 1000).toISOString() : null,
    cancelAtPeriodEnd: subscription.cancel_at_period_end === true,
    unitAmount,
  };
}

export function membershipStatusAllowed(status: string): boolean {
  return ["incomplete", "incomplete_expired", "trialing", "active", "past_due", "canceled", "unpaid", "paused"].includes(status);
}

export type { MembershipPlan };
import { createFileRoute, Link } from "@tanstack/react-router";
import { useQuery, useQueryClient } from "@tanstack/react-query";
import { useServerFn } from "@tanstack/react-start";
import { BookOpen, Check, CreditCard, Save, UserRound } from "lucide-react";
import { useEffect, useState } from "react";
import { toast } from "sonner";
import { useAuth } from "@/hooks/use-auth";
import { assessmentResultSchema } from "@/lib/assessment";
import { FIELDS } from "@/lib/careers";
import { formatMonthlyPrice, hasPaidAccess, MEMBERSHIP_PRICES, type MembershipPlan } from "@/lib/membership";
import { getMemberDashboard, saveMemberProfile } from "@/lib/member.functions";
import { createStripePortalSession } from "@/lib/stripe.functions";

export const Route = createFileRoute("/_authenticated/dashboard")({
  validateSearch: (search: Record<string, unknown>): { checkout: string | undefined } => ({
    checkout: typeof search.checkout === "string" ? search.checkout : undefined,
  }),
  head: () => ({
    meta: [
      { title: "Your member dashboard — NextRung" },
      { name: "description", content: "Manage your NextRung profile, saved career assessments, and paid membership." },
      { property: "og:title", content: "Your member dashboard — NextRung" },
      { property: "og:description", content: "Your career preferences, saved assessments, and membership in one place." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: DashboardPage,
});

function DashboardPage() {
  const { user } = useAuth();
  const search = Route.useSearch();
  const queryClient = useQueryClient();
  const fetchDashboard = useServerFn(getMemberDashboard);
  const saveProfile = useServerFn(saveMemberProfile);
  const createPortal = useServerFn(createStripePortalSession);
  const { data, isLoading, error, refetch } = useQuery({
    queryKey: ["member-dashboard"],
    queryFn: () => fetchDashboard(),
    enabled: Boolean(user),
  });
  const [displayName, setDisplayName] = useState("");
  const [salaryGoal, setSalaryGoal] = useState("");
  const [workEnvironment, setWorkEnvironment] = useState("");
  const [workLifeBalance, setWorkLifeBalance] = useState("");
  const [saving, setSaving] = useState(false);
  const [openingPortal, setOpeningPortal] = useState(false);

  useEffect(() => {
    const preferences = data?.profile?.career_preferences as Record<string, string> | null;
    setDisplayName(data?.profile?.display_name ?? "");
    setSalaryGoal(preferences?.salaryGoal ?? "");
    setWorkEnvironment(preferences?.workEnvironment ?? "");
    setWorkLifeBalance(preferences?.workLifeBalance ?? "");
  }, [data]);

  async function submitProfile(event: React.FormEvent) {
    event.preventDefault();
    setSaving(true);
    try {
      await saveProfile({ data: { displayName, preferences: { salaryGoal, workEnvironment, workLifeBalance } } });
      await queryClient.invalidateQueries({ queryKey: ["member-dashboard"] });
      toast.success("Your profile and career preferences are saved");
    } catch (saveError) {
      toast.error(saveError instanceof Error ? saveError.message : "Your profile could not be saved");
    } finally {
      setSaving(false);
    }
  }

  async function openPortal() {
    setOpeningPortal(true);
    try {
      const result = await createPortal();
      window.location.assign(result.url);
    } catch (portalError) {
      toast.error(portalError instanceof Error ? portalError.message : "The billing portal could not be opened");
      setOpeningPortal(false);
    }
  }

  if (isLoading) return <main className="min-h-screen bg-background px-5 py-16 text-center text-muted-foreground">Loading your dashboard…</main>;
  if (error || !data) return <main className="min-h-screen bg-background px-5 py-16 text-center"><p className="text-destructive">Your dashboard could not be loaded.</p><button onClick={() => void refetch()} className="mt-5 rounded-full bg-primary px-5 py-3 text-primary-foreground">Try again</button></main>;

  const paid = hasPaidAccess(data.membership);
  const plan = (data.membership?.plan ?? "free") as MembershipPlan;

  return (
    <main className="bg-background py-12 sm:py-16">
      <div className="mx-auto max-w-6xl px-5 sm:px-8">
        <p className="text-xs font-semibold uppercase tracking-[0.18em] text-accent-foreground">Member dashboard</p>
        <h1 className="mt-3 font-display text-4xl font-medium text-foreground sm:text-5xl">Welcome{data.profile?.display_name ? `, ${data.profile.display_name}` : " back"}.</h1>
        <p className="mt-4 max-w-2xl text-lg leading-8 text-muted-foreground">Keep your career thinking in one place and return to your saved directions whenever you need them.</p>

        {search.checkout === "success" && !paid && (
          <div role="status" className="mt-8 rounded-2xl border border-accent bg-secondary p-5 text-secondary-foreground">
            Stripe returned you to NextRung. Your membership will unlock after the verified payment event arrives; refresh in a moment if it is not active yet.
            <button onClick={() => void refetch()} className="ml-2 font-semibold underline">Check again</button>
          </div>
        )}

        <section className="mt-10 rounded-3xl border border-border bg-card p-6 sm:p-8">
          <div className="flex flex-col gap-5 sm:flex-row sm:items-center sm:justify-between">
            <div>
              <p className="flex items-center gap-2 text-sm font-semibold text-card-foreground"><CreditCard className="h-5 w-5 text-accent-foreground" aria-hidden="true" /> Your membership</p>
              <h2 className="mt-3 font-display text-3xl font-semibold capitalize text-card-foreground">{plan}</h2>
              <p className="mt-2 text-sm text-muted-foreground">
                {paid ? `${formatMonthlyPrice(MEMBERSHIP_PRICES[plan])} · ${data.membership?.status}` : "Free career directions and role ladders"}
              </p>
              {data.membership?.cancel_at_period_end && <p className="mt-2 text-sm text-muted-foreground">Scheduled to cancel at the end of the current paid period.</p>}
            </div>
            {data.membership?.stripe_customer_id ? (
              <button disabled={openingPortal} onClick={() => void openPortal()} className="rounded-full border border-border px-5 py-3 text-sm font-semibold text-foreground disabled:opacity-60">
                {openingPortal ? "Opening…" : "Manage billing"}
              </button>
            ) : (
              <a href="/#membership" className="rounded-full bg-primary px-5 py-3 text-sm font-semibold text-primary-foreground">See paid plans</a>
            )}
          </div>
        </section>

        <div className="mt-8 grid gap-8 lg:grid-cols-[0.9fr_1.1fr]">
          <section className="rounded-3xl border border-border bg-card p-6 sm:p-8">
            <UserRound className="h-6 w-6 text-accent-foreground" aria-hidden="true" />
            <h2 className="mt-4 font-display text-2xl font-semibold">Profile & career preferences</h2>
            <form onSubmit={(event) => void submitProfile(event)} className="mt-6 space-y-4">
              <label className="block text-sm font-medium">Name<input required maxLength={120} value={displayName} onChange={(event) => setDisplayName(event.target.value)} className="mt-2 w-full rounded-xl border border-input bg-background px-4 py-3" /></label>
              <label className="block text-sm font-medium">Salary goal<input maxLength={40} value={salaryGoal} onChange={(event) => setSalaryGoal(event.target.value)} placeholder="For example: $60,000–$80,000" className="mt-2 w-full rounded-xl border border-input bg-background px-4 py-3" /></label>
              <label className="block text-sm font-medium">Preferred work setting<input maxLength={40} value={workEnvironment} onChange={(event) => setWorkEnvironment(event.target.value)} placeholder="Remote, hybrid, field…" className="mt-2 w-full rounded-xl border border-input bg-background px-4 py-3" /></label>
              <label className="block text-sm font-medium">Work-life priority<input maxLength={40} value={workLifeBalance} onChange={(event) => setWorkLifeBalance(event.target.value)} placeholder="Predictable hours, flexibility…" className="mt-2 w-full rounded-xl border border-input bg-background px-4 py-3" /></label>
              <button disabled={saving} className="inline-flex items-center gap-2 rounded-full bg-primary px-5 py-3 text-sm font-semibold text-primary-foreground disabled:opacity-60"><Save className="h-4 w-4" aria-hidden="true" />{saving ? "Saving…" : "Save profile"}</button>
            </form>
          </section>

          <section className="rounded-3xl border border-border bg-card p-6 sm:p-8">
            <BookOpen className="h-6 w-6 text-accent-foreground" aria-hidden="true" />
            <h2 className="mt-4 font-display text-2xl font-semibold">Saved assessments</h2>
            {data.assessments.length === 0 ? (
              <div className="mt-6 rounded-2xl bg-muted p-5"><p className="text-sm leading-6 text-muted-foreground">You haven’t saved an assessment yet.</p><Link to="/assessment" className="mt-4 inline-flex rounded-full bg-primary px-5 py-3 text-sm font-semibold text-primary-foreground">Take the assessment</Link></div>
            ) : (
              <ul className="mt-6 space-y-4">
                {data.assessments.map((assessment) => {
                  const parsed = assessmentResultSchema.safeParse(assessment.results);
                  const names = parsed.success ? parsed.data.fieldIds.map((id) => FIELDS.find((field) => field.id === id)?.name).filter(Boolean) : [];
                  return (
                    <li key={assessment.id} className="rounded-2xl bg-muted p-5">
                      <p className="text-xs text-muted-foreground">{new Intl.DateTimeFormat("en-US", { dateStyle: "medium" }).format(new Date(assessment.created_at))}</p>
                      <div className="mt-3 flex flex-wrap gap-2">{names.map((name) => <span key={name} className="rounded-full bg-secondary px-3 py-1 text-xs font-semibold text-secondary-foreground">{name}</span>)}</div>
                      <p className="mt-3 flex items-center gap-2 text-sm text-muted-foreground"><Check className="h-4 w-4 text-accent-foreground" aria-hidden="true" /> Suggested starting rung {parsed.success ? parsed.data.rung + 1 : "—"} of 3</p>
                    </li>
                  );
                })}
              </ul>
            )}
          </section>
        </div>
      </div>
    </main>
  );
}
import { createFileRoute, Outlet, redirect } from "@tanstack/react-router";
import { supabase } from "@/integrations/supabase/client";

export const Route = createFileRoute("/_authenticated")({
  ssr: false,
  beforeLoad: async ({ location }) => {
    const { data, error } = await supabase.auth.getUser();
    if (error || !data.user) {
      throw redirect({ to: "/auth", search: { redirect: location.href } });
    }
  },
  component: () => <Outlet />,
});
import { createFileRoute } from "@tanstack/react-router";
import type { SupabaseClient } from "@supabase/supabase-js";
import type { Database } from "@/integrations/supabase/types";
import { membershipStatusAllowed, stripeRequest, subscriptionDetails, verifyStripeSignature, type StripeObject } from "@/lib/stripe.server";

async function syncSubscription(
  eventId: string,
  subscription: StripeObject,
  secretKey: string,
  admin: SupabaseClient<Database>,
  checkout?: { requestId: string; sessionId: string; userId: string; amountTotal: number | null },
) {
  const details = subscriptionDetails(subscription);
  if (!membershipStatusAllowed(details.status)) throw new Error("Unsupported Stripe subscription status");
  if (checkout && (checkout.userId !== details.userId || checkout.amountTotal !== details.unitAmount)) {
    throw new Error("Checkout does not match the subscription member or price");
  }

  const { error } = await admin.rpc("process_stripe_membership_event", {
    p_event_id: eventId,
    p_user_id: details.userId,
    p_stripe_customer_id: details.customerId,
    p_stripe_subscription_id: details.subscriptionId,
    p_plan: details.plan,
    p_status: details.status as Database["public"]["Tables"]["memberships"]["Insert"]["status"],
    p_current_period_end: details.currentPeriodEnd,
    p_cancel_at_period_end: details.cancelAtPeriodEnd,
    p_checkout_request_id: checkout?.requestId ?? null,
    p_checkout_session_id: checkout?.sessionId ?? null,
  });
  if (error) throw new Error("Could not save the verified Stripe membership update");
}

export const Route = createFileRoute("/api/public/stripe/webhook")({
  server: {
    handlers: {
      POST: async ({ request }) => {
        const stripeSecretKey = process.env["STRIPE_SECRET_KEY"];
        const webhookSecret = process.env["STRIPE_WEBHOOK_SECRET"];
        if (!stripeSecretKey || !webhookSecret) return Response.json({ error: "Webhook is not configured" }, { status: 500 });

        const rawBody = await request.text();
        const signature = request.headers.get("stripe-signature") ?? "";
        if (!(await verifyStripeSignature(rawBody, signature, webhookSecret))) {
          return Response.json({ error: "Invalid signature" }, { status: 400 });
        }

        let event: StripeObject;
        try {
          event = JSON.parse(rawBody) as StripeObject;
        } catch {
          return Response.json({ error: "Invalid event" }, { status: 400 });
        }
        const eventId = typeof event.id === "string" ? event.id : "";
        const eventType = typeof event.type === "string" ? event.type : "";
        const eventObject = (event.data as { object?: StripeObject } | undefined)?.object;
        if (!eventId || !eventObject?.id || typeof eventObject.id !== "string") return Response.json({ received: true });

        try {
          const { supabaseAdmin } = await import("@/integrations/supabase/client.server");

          if (eventType === "checkout.session.completed") {
            const session = await stripeRequest<StripeObject>(stripeSecretKey, `/checkout/sessions/${eventObject.id}`);
            const metadata = session.metadata as Record<string, string> | undefined;
            const subscriptionId = typeof session.subscription === "string" ? session.subscription : "";
            if (session.client_reference_id !== metadata?.user_id || !metadata.user_id || !metadata.checkout_request_id || !subscriptionId) {
              throw new Error("Checkout session is missing its member reference");
            }
            const subscription = await stripeRequest<StripeObject>(stripeSecretKey, `/subscriptions/${subscriptionId}`);
            await syncSubscription(eventId, subscription, stripeSecretKey, supabaseAdmin, {
              requestId: metadata.checkout_request_id,
              sessionId: eventObject.id,
              userId: metadata.user_id,
              amountTotal: typeof session.amount_total === "number" ? session.amount_total : null,
            });
          } else if (["customer.subscription.created", "customer.subscription.updated", "customer.subscription.deleted"].includes(eventType)) {
            const subscription = await stripeRequest<StripeObject>(stripeSecretKey, `/subscriptions/${eventObject.id}`);
            await syncSubscription(eventId, subscription, stripeSecretKey, supabaseAdmin);
          } else if (["invoice.paid", "invoice.payment_failed"].includes(eventType)) {
            const parent = eventObject.parent as { subscription_details?: { subscription?: string } } | undefined;
            const subscriptionId = typeof eventObject.subscription === "string" ? eventObject.subscription : parent?.subscription_details?.subscription;
            if (subscriptionId) {
              const subscription = await stripeRequest<StripeObject>(stripeSecretKey, `/subscriptions/${subscriptionId}`);
              await syncSubscription(eventId, subscription, stripeSecretKey, supabaseAdmin);
            }
          }

          return Response.json({ received: true });
        } catch (error) {
          console.error("Stripe webhook processing failed", { eventId, eventType, error });
          return Response.json({ error: "Webhook processing failed" }, { status: 500 });
        }
      },
    },
  },
});
import { createFileRoute, Link, useNavigate } from "@tanstack/react-router";
import { ArrowLeft, ArrowRight, Sparkles } from "lucide-react";
import { useEffect, useState } from "react";
import { supabase } from "@/integrations/supabase/client";
import { lovable } from "@/integrations/lovable";
import { useAuth } from "@/hooks/use-auth";

type AuthSearch = { redirect: string | undefined };

function safeRedirect(value: string | undefined): string {
  return value?.startsWith("/") && !value.startsWith("//") ? value : "/dashboard";
}

export const Route = createFileRoute("/auth")({
  validateSearch: (search: Record<string, unknown>): AuthSearch => ({
    redirect: typeof search.redirect === "string" ? search.redirect : undefined,
  }),
  head: () => ({
    meta: [
      { title: "Member sign in — NextRung" },
      { name: "description", content: "Sign in to save your NextRung career assessments, manage your membership, and access member resources." },
      { property: "og:title", content: "Member sign in — NextRung" },
      { property: "og:description", content: "Access your saved career directions and NextRung membership." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: AuthPage,
});

function GoogleLogo() {
  return (
    <svg aria-hidden="true" width="18" height="18" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
      <path fill="#4285F4" d="M23.49 12.27c0-.79-.07-1.54-.19-2.27H12v4.51h6.47c-.29 1.48-1.14 2.73-2.4 3.58v3h3.86c2.26-2.09 3.56-5.17 3.56-8.82z" />
      <path fill="#34A853" d="M12 24c3.24 0 5.95-1.08 7.93-2.91l-3.86-3c-1.08.72-2.45 1.16-4.07 1.16-3.13 0-5.78-2.11-6.73-4.96H1.29v3.09C3.26 21.3 7.31 24 12 24z" />
      <path fill="#FBBC05" d="M5.27 14.29c-.25-.72-.38-1.49-.38-2.29s.14-1.57.38-2.29V6.62H1.29C.47 8.24 0 10.06 0 12s.47 3.76 1.29 5.38l3.98-3.09z" />
      <path fill="#EA4335" d="M12 4.75c1.77 0 3.35.61 4.6 1.8l3.42-3.42C17.95 1.19 15.24 0 12 0 7.31 0 3.26 2.7 1.29 6.62l3.98 3.09c.95-2.85 3.6-4.96 6.73-4.96z" />
    </svg>
  );
}

function AuthPage() {
  const { user, loading } = useAuth();
  const navigate = useNavigate();
  const search = Route.useSearch();
  const destination = safeRedirect(search.redirect);
  const [mode, setMode] = useState<"sign-in" | "sign-up" | "forgot">("sign-in");
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [busy, setBusy] = useState(false);
  const [message, setMessage] = useState("");
  const [error, setError] = useState("");

  useEffect(() => {
    if (!loading && user) void navigate({ href: destination, replace: true });
  }, [destination, loading, navigate, user]);

  async function oauth(provider: "google" | "lovable") {
    setBusy(true);
    setError("");
    sessionStorage.setItem("nextrung.auth.redirect", destination);
    const result = await lovable.auth.signInWithOAuth(provider, { redirect_uri: window.location.origin });
    if (result.error) {
      setError(result.error.message);
      setBusy(false);
      return;
    }
    if (result.redirected) return;
    const saved = sessionStorage.getItem("nextrung.auth.redirect");
    sessionStorage.removeItem("nextrung.auth.redirect");
    await navigate({ href: safeRedirect(saved ?? destination) });
  }

  async function submit(event: React.FormEvent) {
    event.preventDefault();
    setBusy(true);
    setError("");
    setMessage("");

    if (mode === "forgot") {
      const { error: resetError } = await supabase.auth.resetPasswordForEmail(email, {
        redirectTo: `${window.location.origin}/reset-password`,
      });
      if (resetError) setError(resetError.message);
      else setMessage("Check your email for a secure password-reset link.");
      setBusy(false);
      return;
    }

    if (mode === "sign-up") {
      const { data, error: signUpError } = await supabase.auth.signUp({
        email,
        password,
        options: { data: { full_name: name }, emailRedirectTo: window.location.origin },
      });
      if (signUpError) {
        setError(signUpError.message);
        setBusy(false);
        return;
      }
      if (!data.session) {
        setMessage("Check your email to confirm your account, then sign in.");
        setMode("sign-in");
        setBusy(false);
        return;
      }
    } else {
      const { error: signInError } = await supabase.auth.signInWithPassword({ email, password });
      if (signInError) {
        setError(signInError.message);
        setBusy(false);
        return;
      }
    }
    await navigate({ href: destination });
  }

  return (
    <main className="bg-background px-5 py-12 sm:px-8 sm:py-16">
      <div className="mx-auto max-w-md">
        <Link to="/" className="inline-flex items-center gap-2 text-sm font-semibold text-muted-foreground hover:text-foreground">
          <ArrowLeft className="h-4 w-4" aria-hidden="true" /> Back to NextRung
        </Link>
        <section className="mt-7 rounded-3xl border border-border bg-card p-6 shadow-sm sm:p-8">
          <p className="text-xs font-semibold uppercase tracking-[0.18em] text-accent-foreground">Your NextRung account</p>
          <h1 className="mt-3 font-display text-4xl font-medium text-card-foreground">
            {mode === "sign-up" ? "Create your account" : mode === "forgot" ? "Reset your password" : "Welcome back"}
          </h1>
          <p className="mt-3 text-sm leading-6 text-muted-foreground">
            {mode === "forgot" ? "We’ll email you a secure reset link." : "Save assessments, keep your career preferences, and manage your membership."}
          </p>

          {mode !== "forgot" && (
            <div className="mt-7 space-y-3">
              <button
                type="button"
                disabled={busy}
                onClick={() => void oauth("google")}
                className="flex w-full items-center justify-center gap-2.5 rounded-full border px-3 py-3 text-sm font-medium disabled:opacity-60"
                style={{ backgroundColor: "#FFFFFF", borderColor: "#747775", color: "#1F1F1F" }}
              >
                <GoogleLogo /> Continue with Google
              </button>
              <button
                type="button"
                disabled={busy}
                onClick={() => void oauth("lovable")}
                className="flex w-full items-center justify-center gap-2 rounded-full border border-border bg-secondary px-3 py-3 text-sm font-semibold text-secondary-foreground disabled:opacity-60"
              >
                <Sparkles className="h-4 w-4" aria-hidden="true" /> Continue with Lovable
              </button>
              <div className="flex items-center gap-3 py-2 text-xs uppercase tracking-wide text-muted-foreground">
                <span className="h-px flex-1 bg-border" /> or use email <span className="h-px flex-1 bg-border" />
              </div>
            </div>
          )}

          <form onSubmit={(event) => void submit(event)} className="mt-5 space-y-4">
            {mode === "sign-up" && (
              <label className="block text-sm font-medium text-foreground">
                Your name
                <input required autoComplete="name" value={name} onChange={(event) => setName(event.target.value)} className="mt-2 w-full rounded-xl border border-input bg-background px-4 py-3 text-foreground" />
              </label>
            )}
            <label className="block text-sm font-medium text-foreground">
              Email address
              <input required type="email" autoComplete="email" value={email} onChange={(event) => setEmail(event.target.value)} className="mt-2 w-full rounded-xl border border-input bg-background px-4 py-3 text-foreground" />
            </label>
            {mode !== "forgot" && (
              <label className="block text-sm font-medium text-foreground">
                Password
                <input required minLength={8} type="password" autoComplete={mode === "sign-up" ? "new-password" : "current-password"} value={password} onChange={(event) => setPassword(event.target.value)} className="mt-2 w-full rounded-xl border border-input bg-background px-4 py-3 text-foreground" />
              </label>
            )}
            {message && <p role="status" className="rounded-xl bg-secondary p-3 text-sm leading-6 text-secondary-foreground">{message}</p>}
            {error && <p role="alert" className="rounded-xl bg-destructive/10 p-3 text-sm leading-6 text-destructive">{error}</p>}
            <button disabled={busy} className="inline-flex w-full items-center justify-center gap-2 rounded-full bg-primary px-5 py-3.5 text-sm font-semibold text-primary-foreground disabled:opacity-60">
              {busy ? "Please wait…" : mode === "sign-up" ? "Create account" : mode === "forgot" ? "Send reset link" : "Sign in"}
              {!busy && <ArrowRight className="h-4 w-4" aria-hidden="true" />}
            </button>
          </form>

          <div className="mt-6 flex flex-wrap justify-between gap-3 text-sm">
            {mode === "forgot" ? (
              <button type="button" onClick={() => { setMode("sign-in"); setError(""); }} className="font-semibold text-foreground">Back to sign in</button>
            ) : (
              <>
                <button type="button" onClick={() => { setMode(mode === "sign-in" ? "sign-up" : "sign-in"); setError(""); setMessage(""); }} className="font-semibold text-foreground">
                  {mode === "sign-in" ? "Create an account" : "I already have an account"}
                </button>
                {mode === "sign-in" && <button type="button" onClick={() => { setMode("forgot"); setError(""); }} className="text-muted-foreground">Forgot password?</button>}
              </>
            )}
          </div>
        </section>
      </div>
    </main>
  );
}
import { createFileRoute, Link, useNavigate } from "@tanstack/react-router";
import { useEffect, useState } from "react";
import { supabase } from "@/integrations/supabase/client";

export const Route = createFileRoute("/reset-password")({
  head: () => ({
    meta: [
      { title: "Choose a new password — NextRung" },
      { name: "description", content: "Choose a new password for your NextRung member account." },
      { property: "og:title", content: "Choose a new password — NextRung" },
      { property: "og:description", content: "Securely reset your NextRung member password." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: ResetPasswordPage,
});

function ResetPasswordPage() {
  const navigate = useNavigate();
  const [ready, setReady] = useState(false);
  const [password, setPassword] = useState("");
  const [busy, setBusy] = useState(false);
  const [error, setError] = useState("");

  useEffect(() => {
    const hash = new URLSearchParams(window.location.hash.slice(1));
    setReady(hash.get("type") === "recovery");
  }, []);

  async function submit(event: React.FormEvent) {
    event.preventDefault();
    setBusy(true);
    setError("");
    const { error: updateError } = await supabase.auth.updateUser({ password });
    if (updateError) {
      setError(updateError.message);
      setBusy(false);
      return;
    }
    await navigate({ to: "/dashboard", replace: true });
  }

  return (
    <main className="bg-background px-5 py-16 sm:px-8">
      <section className="mx-auto max-w-md rounded-3xl border border-border bg-card p-7 shadow-sm">
        <h1 className="font-display text-4xl font-medium text-card-foreground">Choose a new password</h1>
        {ready ? (
          <form onSubmit={(event) => void submit(event)} className="mt-7 space-y-5">
            <label className="block text-sm font-medium text-foreground">
              New password
              <input required minLength={8} type="password" autoComplete="new-password" value={password} onChange={(event) => setPassword(event.target.value)} className="mt-2 w-full rounded-xl border border-input bg-background px-4 py-3" />
            </label>
            {error && <p role="alert" className="text-sm text-destructive">{error}</p>}
            <button disabled={busy} className="w-full rounded-full bg-primary px-5 py-3.5 text-sm font-semibold text-primary-foreground disabled:opacity-60">
              {busy ? "Updating…" : "Update password"}
            </button>
          </form>
        ) : (
          <div className="mt-5">
            <p className="leading-7 text-muted-foreground">This reset link is missing or invalid. Request a new one from the sign-in page.</p>
            <Link to="/auth" className="mt-6 inline-flex rounded-full bg-primary px-5 py-3 text-sm font-semibold text-primary-foreground">Back to sign in</Link>
          </div>
        )}
      </section>
    </main>
  );
}
{
  "version": "7",
  "dialect": "postgresql",
  "entries": [
    {
      "idx": 0,
      "version": "7",
      "when": 1797301582610,
      "tag": "0000_create_member_profiles_and_assessments",
      "breakpoints": true
    },
    {
      "idx": 1,
      "version": "7",
      "when": 1797302038944,
      "tag": "0001_create_stripe_membership_records",
      "breakpoints": true
    }
  ]
}
import { Link, useNavigate } from "@tanstack/react-router";
import { useQueryClient } from "@tanstack/react-query";
import { ArrowUpRight, LogOut, Menu, UserRound, X } from "lucide-react";
import { useState } from "react";
import { toast } from "sonner";
import { supabase } from "@/integrations/supabase/client";
import { useAuth } from "@/hooks/use-auth";

const navItems = [
  { to: "/", label: "Home", exact: true },
  { to: "/assessment", label: "Career assessment", exact: false },
] as const;

function Brand() {
  return (
    <Link to="/" className="group flex items-center gap-3" aria-label="NextRung home">
      <span className="flex h-10 w-10 items-end justify-center gap-1 rounded-xl bg-primary p-2.5" aria-hidden="true">
        <span className="h-2 w-1.5 rounded-sm bg-accent" />
        <span className="h-3.5 w-1.5 rounded-sm bg-accent" />
        <span className="h-5 w-1.5 rounded-sm bg-accent" />
      </span>
      <span className="font-display text-2xl font-semibold tracking-tight text-foreground">NextRung</span>
    </Link>
  );
}

export function SiteHeader() {
  const [open, setOpen] = useState(false);
  const { user, loading } = useAuth();
  const queryClient = useQueryClient();
  const navigate = useNavigate();

  async function signOut() {
    await queryClient.cancelQueries();
    queryClient.clear();
    const { error } = await supabase.auth.signOut();
    if (error) {
      toast.error("Could not sign out. Please try again.");
      return;
    }
    setOpen(false);
    await navigate({ to: "/auth", replace: true });
  }

  return (
    <header className="sticky top-0 z-50 border-b border-border/80 bg-background/95 backdrop-blur-md print:hidden">
      <div className="mx-auto flex h-20 max-w-7xl items-center justify-between px-5 sm:px-8 lg:px-10">
        <Brand />
        <nav className="hidden items-center gap-8 md:flex" aria-label="Main navigation">
          {navItems.map((item) => (
            <Link key={item.to} to={item.to} activeOptions={{ exact: item.exact }} className="text-sm font-medium text-muted-foreground transition-colors hover:text-foreground" activeProps={{ className: "text-foreground underline decoration-accent decoration-2 underline-offset-8" }}>
              {item.label}
            </Link>
          ))}
          <a href="/#how-it-works" className="text-sm font-medium text-muted-foreground transition-colors hover:text-foreground">How it works</a>
        </nav>
        <div className="hidden items-center gap-3 md:flex">
          {!loading && (user ? (
            <>
              <Link to="/dashboard" className="inline-flex items-center gap-2 rounded-full border border-border px-4 py-2.5 text-sm font-semibold text-foreground"><UserRound className="h-4 w-4" aria-hidden="true" /> Dashboard</Link>
              <button type="button" onClick={() => void signOut()} className="inline-flex items-center gap-2 rounded-full px-3 py-2 text-sm font-medium text-muted-foreground hover:text-foreground"><LogOut className="h-4 w-4" aria-hidden="true" /> Sign out</button>
            </>
          ) : (
            <>
              <Link to="/auth" className="rounded-full px-4 py-2.5 text-sm font-semibold text-foreground">Sign in</Link>
              <Link to="/assessment" className="inline-flex items-center gap-2 rounded-full bg-primary px-5 py-3 text-sm font-semibold text-primary-foreground transition-transform hover:-translate-y-0.5">Find my path <ArrowUpRight className="h-4 w-4" aria-hidden="true" /></Link>
            </>
          ))}
        </div>
        <button type="button" className="inline-flex h-11 w-11 items-center justify-center rounded-full border border-border text-foreground md:hidden" aria-label={open ? "Close navigation menu" : "Open navigation menu"} aria-expanded={open} aria-controls="mobile-navigation" onClick={() => setOpen((value) => !value)}>
          {open ? <X className="h-5 w-5" /> : <Menu className="h-5 w-5" />}
        </button>
      </div>
      {open && (
        <nav id="mobile-navigation" className="border-t border-border bg-background px-5 py-5 md:hidden" aria-label="Mobile navigation">
          <div className="mx-auto flex max-w-7xl flex-col gap-2">
            {navItems.map((item) => (
              <Link key={item.to} to={item.to} activeOptions={{ exact: item.exact }} onClick={() => setOpen(false)} className="rounded-xl px-4 py-3 text-base font-medium text-muted-foreground hover:bg-secondary hover:text-foreground" activeProps={{ className: "bg-secondary text-foreground" }}>{item.label}</Link>
            ))}
            <a href="/#how-it-works" onClick={() => setOpen(false)} className="rounded-xl px-4 py-3 text-base font-medium text-muted-foreground hover:bg-secondary hover:text-foreground">How it works</a>
            {!loading && (user ? (
              <>
                <Link to="/dashboard" onClick={() => setOpen(false)} className="rounded-xl px-4 py-3 text-base font-semibold text-foreground hover:bg-secondary">Member dashboard</Link>
                <button type="button" onClick={() => void signOut()} className="inline-flex items-center gap-2 rounded-xl px-4 py-3 text-left text-base font-medium text-muted-foreground hover:bg-secondary"><LogOut className="h-4 w-4" aria-hidden="true" /> Sign out</button>
              </>
            ) : (
              <>
                <Link to="/auth" onClick={() => setOpen(false)} className="rounded-xl px-4 py-3 text-base font-semibold text-foreground hover:bg-secondary">Sign in</Link>
                <Link to="/assessment" onClick={() => setOpen(false)} className="mt-2 inline-flex items-center justify-center gap-2 rounded-full bg-primary px-5 py-3 text-sm font-semibold text-primary-foreground">Find my path <ArrowUpRight className="h-4 w-4" aria-hidden="true" /></Link>
              </>
            ))}
          </div>
        </nav>
      )}
    </header>
  );
}
export type Json =
  | string
  | number
  | boolean
  | null
  | { [key: string]: Json | undefined }
  | Json[]

export type Database = {
  // Allows to automatically instantiate createClient with right options
  // instead of createClient<Database, { PostgrestVersion: 'XX' }>(URL, KEY)
  __InternalSupabase: {
    PostgrestVersion: "17.1"
  }
  public: {
    Tables: {
      assessments: {
        Row: {
          answers: NonNullable<Json>
          created_at: string
          id: string
          results: NonNullable<Json>
          user_id: string
        }
        ComputedFields: never
        Insert: {
          answers: NonNullable<Json>
          created_at?: string
          id?: string
          results: NonNullable<Json>
          user_id: string
        }
        Update: {
          answers?: NonNullable<Json>
          created_at?: string
          id?: string
          results?: NonNullable<Json>
          user_id?: string
        }
        Relationships: [
          {
            foreignKeyName: "assessments_user_id_fkey"
            columns: ["user_id"]
            isOneToOne: false
            referencedRelation: "profiles"
            referencedColumns: ["id"]
          },
        ]
      }
      checkout_requests: {
        Row: {
          checkout_url: string | null
          created_at: string
          id: string
          idempotency_key: string
          plan: string
          request_payload: NonNullable<Json>
          status: string
          stripe_session_id: string | null
          updated_at: string
          user_id: string
        }
        ComputedFields: never
        Insert: {
          checkout_url?: string | null
          created_at?: string
          id?: string
          idempotency_key: string
          plan: string
          request_payload: NonNullable<Json>
          status?: string
          stripe_session_id?: string | null
          updated_at?: string
          user_id: string
        }
        Update: {
          checkout_url?: string | null
          created_at?: string
          id?: string
          idempotency_key?: string
          plan?: string
          request_payload?: NonNullable<Json>
          status?: string
          stripe_session_id?: string | null
          updated_at?: string
          user_id?: string
        }
        Relationships: [
          {
            foreignKeyName: "checkout_requests_user_id_fkey"
            columns: ["user_id"]
            isOneToOne: false
            referencedRelation: "profiles"
            referencedColumns: ["id"]
          },
        ]
      }
      memberships: {
        Row: {
          cancel_at_period_end: boolean
          current_period_end: string | null
          plan: string
          status: string
          stripe_customer_id: string | null
          stripe_subscription_id: string | null
          updated_at: string
          user_id: string
        }
        ComputedFields: never
        Insert: {
          cancel_at_period_end?: boolean
          current_period_end?: string | null
          plan?: string
          status?: string
          stripe_customer_id?: string | null
          stripe_subscription_id?: string | null
          updated_at?: string
          user_id: string
        }
        Update: {
          cancel_at_period_end?: boolean
          current_period_end?: string | null
          plan?: string
          status?: string
          stripe_customer_id?: string | null
          stripe_subscription_id?: string | null
          updated_at?: string
          user_id?: string
        }
        Relationships: [
          {
            foreignKeyName: "memberships_user_id_fkey"
            columns: ["user_id"]
            isOneToOne: true
            referencedRelation: "profiles"
            referencedColumns: ["id"]
          },
        ]
      }
      profiles: {
        Row: {
          career_preferences: NonNullable<Json>
          created_at: string
          display_name: string
          id: string
          updated_at: string
        }
        ComputedFields: never
        Insert: {
          career_preferences?: NonNullable<Json>
          created_at?: string
          display_name?: string
          id: string
          updated_at?: string
        }
        Update: {
          career_preferences?: NonNullable<Json>
          created_at?: string
          display_name?: string
          id?: string
          updated_at?: string
        }
        Relationships: []
      }
      stripe_events: {
        Row: {
          id: string
          processed_at: string
        }
        ComputedFields: never
        Insert: {
          id: string
          processed_at?: string
        }
        Update: {
          id?: string
          processed_at?: string
        }
        Relationships: []
      }
    }
    Views: {
      [_ in never]: never
    }
    Functions: {
      process_stripe_membership_event: {
        Args: {
          p_cancel_at_period_end: boolean
          p_checkout_request_id?: string
          p_checkout_session_id?: string
          p_current_period_end: string
          p_event_id: string
          p_plan: string
          p_status: string
          p_stripe_customer_id: string
          p_stripe_subscription_id: string
          p_user_id: string
        }
        Returns: undefined
      }
    }
    Enums: {
      [_ in never]: never
    }
    CompositeTypes: {
      [_ in never]: never
    }
  }
}

type DatabaseWithoutInternals = Omit<Database, "__InternalSupabase">

type DefaultSchema = DatabaseWithoutInternals[Extract<keyof Database, "public">]

export type Tables<
  DefaultSchemaTableNameOrOptions extends
    | keyof (DefaultSchema["Tables"] & DefaultSchema["Views"])
    | { schema: keyof DatabaseWithoutInternals },
  TableName extends (DefaultSchemaTableNameOrOptions extends {
    schema: keyof DatabaseWithoutInternals
  }
    ? keyof (DatabaseWithoutInternals[DefaultSchemaTableNameOrOptions["schema"]]["Tables"] &
        DatabaseWithoutInternals[DefaultSchemaTableNameOrOptions["schema"]]["Views"])
    : never) = never,
> = DefaultSchemaTableNameOrOptions extends {
  schema: keyof DatabaseWithoutInternals
}
  ? (DatabaseWithoutInternals[DefaultSchemaTableNameOrOptions["schema"]]["Tables"] &
      DatabaseWithoutInternals[DefaultSchemaTableNameOrOptions["schema"]]["Views"])[TableName] extends {
      Row: infer R
    }
    ? R
    : never
  : DefaultSchemaTableNameOrOptions extends keyof (DefaultSchema["Tables"] &
        DefaultSchema["Views"])
    ? (DefaultSchema["Tables"] &
        DefaultSchema["Views"])[DefaultSchemaTableNameOrOptions] extends {
        Row: infer R
      }
      ? R
      : never
    : never

export type TablesInsert<
  DefaultSchemaTableNameOrOptions extends
    | keyof DefaultSchema["Tables"]
    | { schema: keyof DatabaseWithoutInternals },
  TableName extends (DefaultSchemaTableNameOrOptions extends {
    schema: keyof DatabaseWithoutInternals
  }
    ? keyof DatabaseWithoutInternals[DefaultSchemaTableNameOrOptions["schema"]]["Tables"]
    : never) = never,
> = DefaultSchemaTableNameOrOptions extends {
  schema: keyof DatabaseWithoutInternals
}
  ? DatabaseWithoutInternals[DefaultSchemaTableNameOrOptions["schema"]]["Tables"][TableName] extends {
      Insert: infer I
    }
    ? I
    : never
  : DefaultSchemaTableNameOrOptions extends keyof DefaultSchema["Tables"]
    ? DefaultSchema["Tables"][DefaultSchemaTableNameOrOptions] extends {
        Insert: infer I
      }
      ? I
      : never
    : never

export type TablesUpdate<
  DefaultSchemaTableNameOrOptions extends
    | keyof DefaultSchema["Tables"]
    | { schema: keyof DatabaseWithoutInternals },
  TableName extends (DefaultSchemaTableNameOrOptions extends {
    schema: keyof DatabaseWithoutInternals
  }
    ? keyof DatabaseWithoutInternals[DefaultSchemaTableNameOrOptions["schema"]]["Tables"]
    : never) = never,
> = DefaultSchemaTableNameOrOptions extends {
  schema: keyof DatabaseWithoutInternals
}
  ? DatabaseWithoutInternals[DefaultSchemaTableNameOrOptions["schema"]]["Tables"][TableName] extends {
      Update: infer U
    }
    ? U
    : never
  : DefaultSchemaTableNameOrOptions extends keyof DefaultSchema["Tables"]
    ? DefaultSchema["Tables"][DefaultSchemaTableNameOrOptions] extends {
        Update: infer U
      }
      ? U
      : never
    : never

export type Enums<
  DefaultSchemaEnumNameOrOptions extends
    | keyof DefaultSchema["Enums"]
    | { schema: keyof DatabaseWithoutInternals },
  EnumName extends (DefaultSchemaEnumNameOrOptions extends {
    schema: keyof DatabaseWithoutInternals
  }
    ? keyof DatabaseWithoutInternals[DefaultSchemaEnumNameOrOptions["schema"]]["Enums"]
    : never) = never,
> = DefaultSchemaEnumNameOrOptions extends {
  schema: keyof DatabaseWithoutInternals
}
  ? DatabaseWithoutInternals[DefaultSchemaEnumNameOrOptions["schema"]]["Enums"][EnumName]
  : DefaultSchemaEnumNameOrOptions extends keyof DefaultSchema["Enums"]
    ? DefaultSchema["Enums"][DefaultSchemaEnumNameOrOptions]
    : never

export type CompositeTypes<
  PublicCompositeTypeNameOrOptions extends
    | keyof DefaultSchema["CompositeTypes"]
    | { schema: keyof DatabaseWithoutInternals },
  CompositeTypeName extends (PublicCompositeTypeNameOrOptions extends {
    schema: keyof DatabaseWithoutInternals
  }
    ? keyof DatabaseWithoutInternals[PublicCompositeTypeNameOrOptions["schema"]]["CompositeTypes"]
    : never) = never,
> = PublicCompositeTypeNameOrOptions extends {
  schema: keyof DatabaseWithoutInternals
}
  ? DatabaseWithoutInternals[PublicCompositeTypeNameOrOptions["schema"]]["CompositeTypes"][CompositeTypeName]
  : PublicCompositeTypeNameOrOptions extends keyof DefaultSchema["CompositeTypes"]
    ? DefaultSchema["CompositeTypes"][PublicCompositeTypeNameOrOptions]
    : never

export const Constants = {
  public: {
    Enums: {},
  },
} as const
export type FieldId = "tech" | "health" | "trades" | "business" | "creative" | "people" | "logistics";
export type Level = "none" | "some" | "experienced";
export type Goal = "start" | "certify" | "advance";
export type Budget = "free" | "100" | "500" | "any";
export type Skill = "problem" | "hands" | "people" | "numbers" | "creative" | "organize" | "computers" | "care";

export interface Field {
  id: FieldId;
  name: string;
  blurb: string;
  skills: Skill[];
  ladder: { level: string; role: string; pay: string; how: string }[];
}

export const FIELDS: Field[] = [
  { id: "tech", name: "Tech & IT", blurb: "Support, networks, cloud, data and code.", skills: ["problem", "computers", "numbers"],
    ladder: [
      { level: "Start", role: "IT Help Desk / Support Technician", pay: "$38k–$55k", how: "Earn an entry IT cert and practice with home labs." },
      { level: "Grow", role: "Systems / Network Administrator, Junior Developer", pay: "$60k–$85k", how: "Add Network+ or Security+, or build 3 portfolio projects." },
      { level: "Lead", role: "Cloud Engineer, Security Analyst, Software Engineer", pay: "$90k–$140k+", how: "Specialize with a cloud or security cert and lead projects." },
    ] },
  { id: "health", name: "Healthcare", blurb: "Patient care, medical support and health admin.", skills: ["care", "people", "organize"],
    ladder: [
      { level: "Start", role: "CNA, Phlebotomist, Medical Assistant", pay: "$34k–$45k", how: "Complete a short state-approved program; many employers pay for it." },
      { level: "Grow", role: "LPN, Surgical Tech, Pharmacy Tech, Medical Coder", pay: "$45k–$65k", how: "Use tuition assistance to earn a 1-year credential." },
      { level: "Lead", role: "Registered Nurse, Health Services Manager", pay: "$75k–$110k+", how: "Bridge programs (LPN→RN) and degree programs, often employer-funded." },
    ] },
  { id: "trades", name: "Skilled Trades", blurb: "Electrical, HVAC, plumbing, welding, construction.", skills: ["hands", "problem"],
    ladder: [
      { level: "Start", role: "Apprentice, Helper, Construction Laborer", pay: "$32k–$45k (paid while you learn)", how: "Join a registered apprenticeship; you earn from day one." },
      { level: "Grow", role: "Journeyman Electrician, HVAC Tech, Welder", pay: "$55k–$80k", how: "Finish apprenticeship hours and pass your state license." },
      { level: "Lead", role: "Master Tradesperson, Foreman, Contractor", pay: "$80k–$120k+", how: "Earn master license; start a business or supervise crews." },
    ] },
  { id: "business", name: "Business & Finance", blurb: "Marketing, sales, accounting, project management.", skills: ["numbers", "organize", "people"],
    ladder: [
      { level: "Start", role: "Admin Assistant, Bookkeeping Clerk, Sales Rep", pay: "$35k–$50k", how: "Learn Excel and a free marketing or bookkeeping cert." },
      { level: "Grow", role: "Marketing Specialist, Accountant, Project Coordinator", pay: "$55k–$80k", how: "Add Google Project Management or QuickBooks certification." },
      { level: "Lead", role: "Project Manager (PMP), Financial Analyst, Ops Manager", pay: "$85k–$130k+", how: "Lead projects, then pursue PMP or CPA-track credentials." },
    ] },
  { id: "creative", name: "Creative & Design", blurb: "Graphic, UX, video, writing and content.", skills: ["creative", "computers"],
    ladder: [
      { level: "Start", role: "Junior Designer, Content Creator, Production Assistant", pay: "$35k–$50k", how: "Build a portfolio of 5–8 real or practice projects." },
      { level: "Grow", role: "Graphic / UX Designer, Video Editor, Copywriter", pay: "$55k–$80k", how: "Specialize and earn a UX or Adobe credential." },
      { level: "Lead", role: "Senior / Lead Designer, Creative Director", pay: "$90k–$140k+", how: "Lead brands or products and mentor others." },
    ] },
  { id: "people", name: "Education & Social Services", blurb: "Teaching, coaching, counseling and community work.", skills: ["people", "care"],
    ladder: [
      { level: "Start", role: "Teacher's Aide, Childcare Worker, Case Aide", pay: "$28k–$40k", how: "Get a CDA or paraprofessional credential; many are grant-funded." },
      { level: "Grow", role: "Substitute/Licensed Teacher, Case Manager, Peer Specialist", pay: "$45k–$65k", how: "Alternative certification or a state peer specialist program." },
      { level: "Lead", role: "Counselor, Social Worker, School Administrator", pay: "$60k–$100k+", how: "Graduate degrees, often with loan forgiveness programs." },
    ] },
  { id: "logistics", name: "Logistics & Transportation", blurb: "Driving, warehousing, supply chain.", skills: ["organize", "hands"],
    ladder: [
      { level: "Start", role: "Warehouse Associate, Forklift Operator, Delivery Driver", pay: "$33k–$45k", how: "Forklift certification in a day; many employers train free." },
      { level: "Grow", role: "CDL Truck Driver, Inventory / Logistics Coordinator", pay: "$50k–$75k", how: "Company-sponsored CDL programs cover tuition." },
      { level: "Lead", role: "Supply Chain Analyst, Logistics / Fleet Manager", pay: "$70k–$110k+", how: "Add an APICS/ASCM credential and lead teams." },
    ] },
];

export function rankFields(interests: FieldId[], skills: Skill[]): { field: Field; score: number }[] {
  return FIELDS.map((field) => {
    const interest = interests.includes(field.id) ? 3 : 0;
    const skill = field.skills.filter((s) => skills.includes(s)).length;
    return { field, score: interest + skill };
  })
    .filter((result) => result.score > 0)
    .sort((a, b) => b.score - a.score)
    .slice(0, 3);
}

export function startRung(level: Level, goal: Goal): number {
  const base = level === "none" ? 0 : level === "some" ? 1 : 2;
  return goal === "advance" ? Math.min(base + (base === 0 ? 1 : 0), 2) : base;
}
export const MEMBERSHIP_PRICES = {
  free: 0,
  premium: 8.99,
  professional: 12.99,
} as const;

export const STRIPE_PRICE_IDS = {
  premium: "price_1UmlXcQhvuwXAkTbAYz3ZTPk",
  professional: "price_1UmlXfQhvuwXAkTbCCDJfKE2",
} as const;

export type PaidPlan = keyof typeof STRIPE_PRICE_IDS;
export type MembershipPlan = "free" | PaidPlan;

export type MembershipSnapshot = {
  plan: MembershipPlan;
  status: string;
  current_period_end: string | null;
  stripe_customer_id?: string | null;
  stripe_subscription_id?: string | null;
  cancel_at_period_end?: boolean;
};

export function formatMonthlyPrice(price: number): string {
  return `$${price.toFixed(2)} / month`;
}

export function hasPaidAccess(
  membership: { plan: string; status: string; current_period_end: string | null } | null | undefined,
  now = new Date(),
): boolean {
  if (!membership || membership.plan === "free") return false;
  if (membership.status !== "active" && membership.status !== "trialing") return false;
  if (!membership.current_period_end) return false;
  return new Date(membership.current_period_end).getTime() > now.getTime();
}

export function planForStripePrice(priceId: string): PaidPlan | null {
  if (priceId === STRIPE_PRICE_IDS.premium) return "premium";
  if (priceId === STRIPE_PRICE_IDS.professional) return "professional";
  return null;
}
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import {
  Outlet,
  Link,
  createRootRouteWithContext,
  useRouter,
  HeadContent,
  Scripts,
  type ErrorComponentProps,
} from "@tanstack/react-router";
import { useEffect, type ReactNode } from "react";

import appCss from "../styles.css?url";
import { reportLovableError } from "../lib/lovable-error-reporting";
import { SiteFooter } from "../components/site-footer";
import { SiteHeader } from "../components/site-header";
import { Toaster } from "../components/ui/sonner";
import { AuthProvider } from "../hooks/use-auth";

function NotFoundComponent() {
  return (
    <div className="flex min-h-screen items-center justify-center bg-background px-4">
      <div className="max-w-md text-center">
        <h1 className="text-7xl font-bold text-foreground">404</h1>
        <h2 className="mt-4 text-xl font-semibold text-foreground">Page not found</h2>
        <p className="mt-2 text-sm text-muted-foreground">
          The page you're looking for doesn't exist or has been moved.
        </p>
        <div className="mt-6">
          <Link
            to="/"
            className="inline-flex items-center justify-center rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary/90"
          >
            Go home
          </Link>
        </div>
      </div>
    </div>
  );
}

function ErrorComponent({ error, reset }: ErrorComponentProps) {
  console.error(error);
  const router = useRouter();
  useEffect(() => {
    reportLovableError(error, { boundary: "tanstack_root_error_component" });
  }, [error]);

  return (
    <div className="flex min-h-screen items-center justify-center bg-background px-4">
      <div className="max-w-md text-center">
        <h1 className="text-xl font-semibold tracking-tight text-foreground">
          This page didn't load
        </h1>
        <p className="mt-2 text-sm text-muted-foreground">
          Something went wrong on our end. You can try refreshing or head back home.
        </p>
        <div className="mt-6 flex flex-wrap justify-center gap-2">
          <button
            onClick={() => {
              router.invalidate();
              reset();
            }}
            className="inline-flex items-center justify-center rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground transition-colors hover:bg-primary/90"
          >
            Try again
          </button>
          <a
            href="/"
            className="inline-flex items-center justify-center rounded-md border border-input bg-background px-4 py-2 text-sm font-medium text-foreground transition-colors hover:bg-accent"
          >
            Go home
          </a>
        </div>
      </div>
    </div>
  );
}

export const Route = createRootRouteWithContext<{ queryClient: QueryClient }>()({
  head: () => ({
    // Replace these placeholders with the app's name and description when first building the app.
    // Each content route, / included, must still set its own head(). Never add og:image or
    // twitter:image here: every page without its own would inherit the root's preview image.
    meta: [
      { charSet: "utf-8" },
      { name: "viewport", content: "width=device-width, initial-scale=1" },
      { title: "NextRung" },
      { name: "description", content: "Career directions and practical training options shaped around you." },
      { name: "author", content: "NextRung" },
      { property: "og:title", content: "NextRung" },
      { property: "og:description", content: "Career directions and practical training options shaped around you." },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
      { name: "twitter:site", content: "@Lovable" },
    ],
    links: [
      {
        rel: "stylesheet",
        href: appCss,
      },
      { rel: "preconnect", href: "https://fonts.googleapis.com" },
      { rel: "stylesheet", href: "https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Manrope:wght@400;500;600;700&display=swap" },
      { rel: "icon", href: "/favicon.ico", type: "image/x-icon" },
    ],
  }),
  shellComponent: RootShell,
  component: RootComponent,
  notFoundComponent: NotFoundComponent,
  errorComponent: ErrorComponent,
});

function RootShell({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <head>
        <HeadContent />
      </head>
      <body>
        {children}
        <Scripts />
      </body>
    </html>
  );
}

function RootComponent() {
  const { queryClient } = Route.useRouteContext();

  return (
    <QueryClientProvider client={queryClient}>
      <SiteHeader />
      {/* Required: nested routes render here. Removing <Outlet /> breaks all child routes. */}
      <Outlet />
      <SiteFooter />
    </QueryClientProvider>
  );
}
import { createFileRoute, Link } from "@tanstack/react-router";
import {
  ArrowRight,
  ArrowUpRight,
  BadgeCheck,
  BookOpen,
  Check,
  Compass,
  Quote,
  Route as RouteIcon,
  Sparkles,
  Target,
} from "lucide-react";
import { MEMBERSHIP_PRICES, formatMonthlyPrice } from "../lib/membership";
import { CheckoutButton } from "../components/checkout-button";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "NextRung — Find your next career move" },
      {
        name: "description",
        content: "Discover career directions that fit your interests, experience, goals, and budget with NextRung's free career assessment.",
      },
      { property: "og:title", content: "NextRung — Find your next career move" },
      {
        property: "og:description",
        content: "A thoughtful career assessment with practical training options for your next step.",
      },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: HomePage,
});

const steps = [
  {
    number: "01",
    icon: Compass,
    title: "Tell us where you are",
    text: "Share your education, experience, strengths, interests, and the kind of working life you want.",
  },
  {
    number: "02",
    icon: Target,
    title: "See your strongest directions",
    text: "Get a focused shortlist of career areas, with a suggested place to begin based on your experience.",
  },
  {
    number: "03",
    icon: RouteIcon,
    title: "Take a practical next step",
    text: "Explore training providers that fit your budget and turn uncertainty into a manageable plan.",
  },
];

const plans = [
  {
    name: "Free",
    price: formatMonthlyPrice(MEMBERSHIP_PRICES.free),
    note: "Start exploring today",
    features: ["Eight-part career assessment", "Top three career directions", "Budget-aware training links"],
    available: true,
  },
  {
    name: "Premium",
    price: formatMonthlyPrice(MEMBERSHIP_PRICES.premium),
    note: "For an ongoing career plan",
    features: ["Saved assessments and careers", "Personalized career roadmaps", "Progress tracking and reports"],
    available: false,
  },
  {
    name: "Professional",
    price: formatMonthlyPrice(MEMBERSHIP_PRICES.professional),
    note: "For deeper advancement planning",
    features: ["Everything in Premium", "Advanced development resources", "Long-term goal planning"],
    available: false,
  },
];

const sampleTestimonials = [
  {
    quote: "I stopped scrolling through endless job lists and finally had three realistic directions to research.",
    name: "Sample college graduate",
    detail: "Illustrative testimonial",
  },
  {
    quote: "The budget filter made training feel possible. I could see where to begin without committing to a costly program.",
    name: "Sample career changer",
    detail: "Illustrative testimonial",
  },
  {
    quote: "It connected what I enjoy doing with roles I had never thought to explore.",
    name: "Sample early-career professional",
    detail: "Illustrative testimonial",
  },
];

function HomePage() {
  return (
    <main className="overflow-hidden bg-background">
      <section className="relative border-b border-border">
        <div className="pointer-events-none absolute inset-0 grid-paper opacity-50" aria-hidden="true" />
        <div className="relative mx-auto grid max-w-7xl items-center gap-14 px-5 pb-20 pt-16 sm:px-8 sm:pb-24 sm:pt-20 lg:grid-cols-[1.08fr_0.92fr] lg:px-10 lg:pb-28 lg:pt-24">
          <div>
            <div className="inline-flex items-center gap-2 rounded-full border border-accent/60 bg-secondary px-4 py-2 text-xs font-semibold uppercase tracking-[0.16em] text-secondary-foreground">
              <Sparkles className="h-3.5 w-3.5 text-accent-foreground" aria-hidden="true" />
              Your next move starts here
            </div>
            <h1 className="mt-7 max-w-3xl font-display text-5xl font-medium leading-[1.04] tracking-[-0.035em] text-foreground sm:text-6xl lg:text-7xl">
              A career path built around <span className="italic text-primary">who you are.</span>
            </h1>
            <p className="mt-7 max-w-xl text-lg leading-8 text-muted-foreground">
              Turn your interests, experience, and ambition into clear career directions — with training options that respect your budget.
            </p>
            <div className="mt-9 flex flex-col gap-3 sm:flex-row">
              <Link
                to="/assessment"
                className="inline-flex items-center justify-center gap-2 rounded-full bg-primary px-7 py-4 text-sm font-semibold text-primary-foreground shadow-lg transition-transform hover:-translate-y-0.5"
              >
                Take the free assessment <ArrowRight className="h-4 w-4" aria-hidden="true" />
              </Link>
              <a
                href="#how-it-works"
                className="inline-flex items-center justify-center gap-2 rounded-full border border-border bg-card px-7 py-4 text-sm font-semibold text-foreground transition-colors hover:border-accent"
              >
                See how it works
              </a>
            </div>
            <div className="mt-9 flex flex-wrap gap-x-6 gap-y-3 text-sm text-muted-foreground">
              {["About 4 minutes", "No sign-up required", "Free to explore"].map((item) => (
                <span key={item} className="inline-flex items-center gap-2">
                  <Check className="h-4 w-4 text-accent-foreground" aria-hidden="true" /> {item}
                </span>
              ))}
            </div>
          </div>

          <div className="relative mx-auto w-full max-w-lg lg:mx-0">
            <div className="absolute -inset-5 -rotate-3 rounded-[2rem] bg-secondary" aria-hidden="true" />
            <div className="relative rounded-[1.75rem] border border-primary-foreground/15 bg-primary p-6 text-primary-foreground shadow-2xl sm:p-8">
              <div className="flex items-start justify-between gap-4">
                <div>
                  <p className="text-xs font-semibold uppercase tracking-[0.18em] text-accent">Your career direction</p>
                  <p className="mt-2 font-display text-3xl">A clearer next rung</p>
                </div>
                <span className="rounded-full border border-primary-foreground/20 p-3">
                  <Compass className="h-6 w-6 text-accent" aria-hidden="true" />
                </span>
              </div>
              <div className="mt-8 space-y-3">
                {[
                  ["Discover", "Match your strengths to career areas"],
                  ["Prepare", "Find training within your budget"],
                  ["Advance", "Move forward with a practical focus"],
                ].map(([title, text], index) => (
                  <div key={title} className="flex items-center gap-4 rounded-2xl border border-primary-foreground/15 bg-primary-foreground/5 p-4">
                    <span className="flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-accent font-display text-lg font-semibold text-accent-foreground">
                      {index + 1}
                    </span>
                    <div>
                      <p className="font-semibold">{title}</p>
                      <p className="mt-0.5 text-sm text-primary-foreground/65">{text}</p>
                    </div>
                  </div>
                ))}
              </div>
              <div className="mt-6 flex items-center gap-3 rounded-2xl bg-primary-foreground/10 p-4">
                <BadgeCheck className="h-5 w-5 shrink-0 text-accent" aria-hidden="true" />
                <p className="text-sm text-primary-foreground/75">Built around your goals — not a one-size-fits-all answer.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section className="border-b border-border bg-card">
        <div className="mx-auto grid max-w-7xl gap-6 px-5 py-8 sm:grid-cols-3 sm:px-8 lg:px-10">
          {[
            ["8 thoughtful questions", "A complete picture of you"],
            ["3 tailored directions", "A focused place to start"],
            ["Provider-direct links", "Research training firsthand"],
          ].map(([title, text]) => (
            <div key={title} className="flex items-center gap-3">
              <span className="h-8 w-1 rounded-full bg-accent" aria-hidden="true" />
              <div>
                <p className="font-semibold text-foreground">{title}</p>
                <p className="text-sm text-muted-foreground">{text}</p>
              </div>
            </div>
          ))}
        </div>
      </section>

      <section id="how-it-works" className="scroll-mt-24 py-20 sm:py-24">
        <div className="mx-auto max-w-7xl px-5 sm:px-8 lg:px-10">
          <div className="max-w-2xl">
            <p className="text-xs font-semibold uppercase tracking-[0.2em] text-accent-foreground">How NextRung works</p>
            <h2 className="mt-4 font-display text-4xl font-medium tracking-tight text-foreground sm:text-5xl">From “Where do I start?” to a plan you can use.</h2>
            <p className="mt-5 text-lg leading-8 text-muted-foreground">No jargon, no endless catalog. Just a structured way to understand your options and choose a next step.</p>
          </div>
          <div className="mt-12 grid gap-5 md:grid-cols-3">
            {steps.map((step) => (
              <article key={step.number} className="group rounded-3xl border border-border bg-card p-7 transition-colors hover:border-accent">
                <div className="flex items-center justify-between">
                  <span className="flex h-12 w-12 items-center justify-center rounded-2xl bg-secondary text-secondary-foreground">
                    <step.icon className="h-5 w-5" aria-hidden="true" />
                  </span>
                  <span className="font-display text-3xl text-accent">{step.number}</span>
                </div>
                <h3 className="mt-7 font-display text-2xl font-semibold text-card-foreground">{step.title}</h3>
                <p className="mt-3 leading-7 text-muted-foreground">{step.text}</p>
              </article>
            ))}
          </div>
        </div>
      </section>

      <section className="bg-primary py-20 text-primary-foreground sm:py-24">
        <div className="mx-auto grid max-w-7xl items-center gap-12 px-5 sm:px-8 lg:grid-cols-[0.9fr_1.1fr] lg:px-10">
          <div>
            <p className="text-xs font-semibold uppercase tracking-[0.2em] text-accent">The whole you belongs in the plan</p>
            <h2 className="mt-4 font-display text-4xl font-medium tracking-tight sm:text-5xl">More than a list of job titles.</h2>
            <p className="mt-5 max-w-lg text-lg leading-8 text-primary-foreground/70">
              A useful direction considers where you are now, how you want to work, and what you are willing to invest in your growth.
            </p>
            <Link to="/assessment" className="mt-8 inline-flex items-center gap-2 rounded-full bg-accent px-6 py-3.5 text-sm font-semibold text-accent-foreground transition-transform hover:-translate-y-0.5">
              Build my career directions <ArrowUpRight className="h-4 w-4" aria-hidden="true" />
            </Link>
          </div>
          <div className="grid gap-4 sm:grid-cols-2">
            {[
              ["Education & experience", "Start from your real background, not an ideal résumé."],
              ["Interests & strengths", "Focus on fields that connect with what you enjoy and do well."],
              ["Salary & lifestyle goals", "Name the future you want without treating a goal as a guarantee."],
              ["Training & certification", "See options that fit your budget and willingness to certify."],
            ].map(([title, text]) => (
              <div key={title} className="rounded-2xl border border-primary-foreground/15 bg-primary-foreground/5 p-6">
                <BookOpen className="h-5 w-5 text-accent" aria-hidden="true" />
                <h3 className="mt-4 font-semibold">{title}</h3>
                <p className="mt-2 text-sm leading-6 text-primary-foreground/65">{text}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      <section id="membership" className="scroll-mt-24 py-20 sm:py-24">
        <div className="mx-auto max-w-7xl px-5 sm:px-8 lg:px-10">
          <div className="mx-auto max-w-2xl text-center">
            <p className="text-xs font-semibold uppercase tracking-[0.2em] text-accent-foreground">Membership</p>
            <h2 className="mt-4 font-display text-4xl font-medium tracking-tight sm:text-5xl">Start free. Grow when you’re ready.</h2>
            <p className="mt-5 text-lg leading-8 text-muted-foreground">The assessment is available now. Paid memberships are planned and are not yet accepting payment.</p>
          </div>
          <div className="mt-12 grid gap-5 lg:grid-cols-3">
            {plans.map((plan) => (
              <article key={plan.name} className={`flex flex-col rounded-3xl border p-7 ${plan.available ? "border-accent bg-card shadow-xl" : "border-border bg-card"}`}>
                <div className="flex items-center justify-between gap-4">
                  <h3 className="font-display text-2xl font-semibold">{plan.name}</h3>
                  {plan.available && <span className="rounded-full bg-secondary px-3 py-1 text-xs font-semibold text-secondary-foreground">Available now</span>}
                </div>
                <p className="mt-6 font-display text-3xl font-semibold text-foreground">{plan.price}</p>
                <p className="mt-2 text-sm text-muted-foreground">{plan.note}</p>
                <ul className="mt-7 flex-1 space-y-3">
                  {plan.features.map((feature) => (
                    <li key={feature} className="flex gap-3 text-sm leading-6 text-muted-foreground">
                      <Check className="mt-1 h-4 w-4 shrink-0 text-accent-foreground" aria-hidden="true" /> {feature}
                    </li>
                  ))}
                </ul>
                {plan.available ? (
                  <Link to="/assessment" className="mt-8 inline-flex items-center justify-center gap-2 rounded-full bg-primary px-5 py-3.5 text-sm font-semibold text-primary-foreground">
                    Start for free <ArrowRight className="h-4 w-4" aria-hidden="true" />
                  </Link>
                ) : (
                  <button type="button" disabled className="mt-8 cursor-not-allowed rounded-full border border-border px-5 py-3.5 text-sm font-semibold text-muted-foreground opacity-70">
                    Not yet available
                  </button>
                )}
              </article>
            ))}
          </div>
        </div>
      </section>

      <section className="border-y border-border bg-secondary/60 py-20 sm:py-24">
        <div className="mx-auto max-w-7xl px-5 sm:px-8 lg:px-10">
          <div className="flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
            <div>
              <p className="text-xs font-semibold uppercase tracking-[0.2em] text-accent-foreground">What the experience can feel like</p>
              <h2 className="mt-4 font-display text-4xl font-medium tracking-tight sm:text-5xl">Sample member stories</h2>
            </div>
            <p className="max-w-sm text-sm leading-6 text-muted-foreground">Clearly labeled sample content for layout illustration — these are not real customer reviews.</p>
          </div>
          <div className="mt-10 grid gap-5 md:grid-cols-3">
            {sampleTestimonials.map((testimonial) => (
              <figure key={testimonial.name} className="rounded-3xl border border-border bg-card p-7">
                <Quote className="h-7 w-7 text-accent" aria-hidden="true" />
                <blockquote className="mt-5 font-display text-xl leading-8 text-card-foreground">“{testimonial.quote}”</blockquote>
                <figcaption className="mt-6 border-t border-border pt-4">
                  <p className="text-sm font-semibold text-foreground">{testimonial.name}</p>
                  <p className="mt-1 text-xs uppercase tracking-wide text-muted-foreground">{testimonial.detail}</p>
                </figcaption>
              </figure>
            ))}
          </div>
        </div>
      </section>

      <section className="py-20 sm:py-24">
        <div className="mx-auto max-w-5xl px-5 text-center sm:px-8">
          <p className="font-display text-xl italic text-accent-foreground">Your next rung is within reach.</p>
          <h2 className="mt-4 font-display text-4xl font-medium tracking-tight sm:text-6xl">Let’s find the direction that fits you.</h2>
          <p className="mx-auto mt-5 max-w-xl text-lg leading-8 text-muted-foreground">Eight thoughtful questions. Three career directions. One practical place to begin.</p>
          <Link to="/assessment" className="mt-8 inline-flex items-center justify-center gap-2 rounded-full bg-primary px-8 py-4 text-sm font-semibold text-primary-foreground shadow-lg transition-transform hover:-translate-y-0.5">
            Take the free assessment <ArrowRight className="h-4 w-4" aria-hidden="true" />
          </Link>
        </div>
      </section>
    </main>
  );
}
import { createFileRoute, Link } from "@tanstack/react-router";
import {
  ArrowRight,
  ArrowUpRight,
  BadgeCheck,
  BookOpen,
  Check,
  Compass,
  Quote,
  Route as RouteIcon,
  Sparkles,
  Target,
} from "lucide-react";
import { MEMBERSHIP_PRICES, formatMonthlyPrice } from "../lib/membership";
import { CheckoutButton } from "../components/checkout-button";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "NextRung — Find your next career move" },
      {
        name: "description",
        content: "Discover career directions that fit your interests, experience, goals, and budget with NextRung's free career assessment.",
      },
      { property: "og:title", content: "NextRung — Find your next career move" },
      {
        property: "og:description",
        content: "A thoughtful career assessment with practical training options for your next step.",
      },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: HomePage,
});

const steps = [
  {
    number: "01",
    icon: Compass,
    title: "Tell us where you are",
    text: "Share your education, experience, strengths, interests, and the kind of working life you want.",
  },
  {
    number: "02",
    icon: Target,
    title: "See your strongest directions",
    text: "Get a focused shortlist of career areas, with a suggested place to begin based on your experience.",
  },
  {
    number: "03",
    icon: RouteIcon,
    title: "Take a practical next step",
    text: "Explore training providers that fit your budget and turn uncertainty into a manageable plan.",
  },
];

const plans = [
  {
    name: "Free",
    price: formatMonthlyPrice(MEMBERSHIP_PRICES.free),
    note: "Start exploring today",
    features: ["Eight-part career assessment", "Top three career directions", "Budget-aware training links"],
    available: true,
  },
  {
    name: "Premium",
    price: formatMonthlyPrice(MEMBERSHIP_PRICES.premium),
    note: "For an ongoing career plan",
    features: ["Saved assessments and careers", "Personalized career roadmaps", "Progress tracking and reports"],
    available: false,
  },
  {
    name: "Professional",
    price: formatMonthlyPrice(MEMBERSHIP_PRICES.professional),
    note: "For deeper advancement planning",
    features: ["Everything in Premium", "Advanced development resources", "Long-term goal planning"],
    available: false,
  },
];

const sampleTestimonials = [
  {
    quote: "I stopped scrolling through endless job lists and finally had three realistic directions to research.",
    name: "Sample college graduate",
    detail: "Illustrative testimonial",
  },
  {
    quote: "The budget filter made training feel possible. I could see where to begin without committing to a costly program.",
    name: "Sample career changer",
    detail: "Illustrative testimonial",
  },
  {
    quote: "It connected what I enjoy doing with roles I had never thought to explore.",
    name: "Sample early-career professional",
    detail: "Illustrative testimonial",
  },
];

function HomePage() {
  return (
    <main className="overflow-hidden bg-background">
      <section className="relative border-b border-border">
        <div className="pointer-events-none absolute inset-0 grid-paper opacity-50" aria-hidden="true" />
        <div className="relative mx-auto grid max-w-7xl items-center gap-14 px-5 pb-20 pt-16 sm:px-8 sm:pb-24 sm:pt-20 lg:grid-cols-[1.08fr_0.92fr] lg:px-10 lg:pb-28 lg:pt-24">
          <div>
            <div className="inline-flex items-center gap-2 rounded-full border border-accent/60 bg-secondary px-4 py-2 text-xs font-semibold uppercase tracking-[0.16em] text-secondary-foreground">
              <Sparkles className="h-3.5 w-3.5 text-accent-foreground" aria-hidden="true" />
              Your next move starts here
            </div>
            <h1 className="mt-7 max-w-3xl font-display text-5xl font-medium leading-[1.04] tracking-[-0.035em] text-foreground sm:text-6xl lg:text-7xl">
              A career path built around <span className="italic text-primary">who you are.</span>
            </h1>
            <p className="mt-7 max-w-xl text-lg leading-8 text-muted-foreground">
              Turn your interests, experience, and ambition into clear career directions — with training options that respect your budget.
            </p>
            <div className="mt-9 flex flex-col gap-3 sm:flex-row">
              <Link
                to="/assessment"
                className="inline-flex items-center justify-center gap-2 rounded-full bg-primary px-7 py-4 text-sm font-semibold text-primary-foreground shadow-lg transition-transform hover:-translate-y-0.5"
              >
                Take the free assessment <ArrowRight className="h-4 w-4" aria-hidden="true" />
              </Link>
              <a
                href="#how-it-works"
                className="inline-flex items-center justify-center gap-2 rounded-full border border-border bg-card px-7 py-4 text-sm font-semibold text-foreground transition-colors hover:border-accent"
              >
                See how it works
              </a>
            </div>
            <div className="mt-9 flex flex-wrap gap-x-6 gap-y-3 text-sm text-muted-foreground">
              {["About 4 minutes", "No sign-up required", "Free to explore"].map((item) => (
                <span key={item} className="inline-flex items-center gap-2">
                  <Check className="h-4 w-4 text-accent-foreground" aria-hidden="true" /> {item}
                </span>
              ))}
            </div>
          </div>

          <div className="relative mx-auto w-full max-w-lg lg:mx-0">
            <div className="absolute -inset-5 -rotate-3 rounded-[2rem] bg-secondary" aria-hidden="true" />
            <div className="relative rounded-[1.75rem] border border-primary-foreground/15 bg-primary p-6 text-primary-foreground shadow-2xl sm:p-8">
              <div className="flex items-start justify-between gap-4">
                <div>
                  <p className="text-xs font-semibold uppercase tracking-[0.18em] text-accent">Your career direction</p>
                  <p className="mt-2 font-display text-3xl">A clearer next rung</p>
                </div>
                <span className="rounded-full border border-primary-foreground/20 p-3">
                  <Compass className="h-6 w-6 text-accent" aria-hidden="true" />
                </span>
              </div>
              <div className="mt-8 space-y-3">
                {[
                  ["Discover", "Match your strengths to career areas"],
                  ["Prepare", "Find training within your budget"],
                  ["Advance", "Move forward with a practical focus"],
                ].map(([title, text], index) => (
                  <div key={title} className="flex items-center gap-4 rounded-2xl border border-primary-foreground/15 bg-primary-foreground/5 p-4">
                    <span className="flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-accent font-display text-lg font-semibold text-accent-foreground">
                      {index + 1}
                    </span>
                    <div>
                      <p className="font-semibold">{title}</p>
                      <p className="mt-0.5 text-sm text-primary-foreground/65">{text}</p>
                    </div>
                  </div>
                ))}
              </div>
              <div className="mt-6 flex items-center gap-3 rounded-2xl bg-primary-foreground/10 p-4">
                <BadgeCheck className="h-5 w-5 shrink-0 text-accent" aria-hidden="true" />
                <p className="text-sm text-primary-foreground/75">Built around your goals — not a one-size-fits-all answer.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section className="border-b border-border bg-card">
        <div className="mx-auto grid max-w-7xl gap-6 px-5 py-8 sm:grid-cols-3 sm:px-8 lg:px-10">
          {[
            ["8 thoughtful questions", "A complete picture of you"],
            ["3 tailored directions", "A focused place to start"],
            ["Provider-direct links", "Research training firsthand"],
          ].map(([title, text]) => (
            <div key={title} className="flex items-center gap-3">
              <span className="h-8 w-1 rounded-full bg-accent" aria-hidden="true" />
              <div>
                <p className="font-semibold text-foreground">{title}</p>
                <p className="text-sm text-muted-foreground">{text}</p>
              </div>
            </div>
          ))}
        </div>
      </section>

      <section id="how-it-works" className="scroll-mt-24 py-20 sm:py-24">
        <div className="mx-auto max-w-7xl px-5 sm:px-8 lg:px-10">
          <div className="max-w-2xl">
            <p className="text-xs font-semibold uppercase tracking-[0.2em] text-accent-foreground">How NextRung works</p>
            <h2 className="mt-4 font-display text-4xl font-medium tracking-tight text-foreground sm:text-5xl">From “Where do I start?” to a plan you can use.</h2>
            <p className="mt-5 text-lg leading-8 text-muted-foreground">No jargon, no endless catalog. Just a structured way to understand your options and choose a next step.</p>
          </div>
          <div className="mt-12 grid gap-5 md:grid-cols-3">
            {steps.map((step) => (
              <article key={step.number} className="group rounded-3xl border border-border bg-card p-7 transition-colors hover:border-accent">
                <div className="flex items-center justify-between">
                  <span className="flex h-12 w-12 items-center justify-center rounded-2xl bg-secondary text-secondary-foreground">
                    <step.icon className="h-5 w-5" aria-hidden="true" />
                  </span>
                  <span className="font-display text-3xl text-accent">{step.number}</span>
                </div>
                <h3 className="mt-7 font-display text-2xl font-semibold text-card-foreground">{step.title}</h3>
                <p className="mt-3 leading-7 text-muted-foreground">{step.text}</p>
              </article>
            ))}
          </div>
        </div>
      </section>

      <section className="bg-primary py-20 text-primary-foreground sm:py-24">
        <div className="mx-auto grid max-w-7xl items-center gap-12 px-5 sm:px-8 lg:grid-cols-[0.9fr_1.1fr] lg:px-10">
          <div>
            <p className="text-xs font-semibold uppercase tracking-[0.2em] text-accent">The whole you belongs in the plan</p>
            <h2 className="mt-4 font-display text-4xl font-medium tracking-tight sm:text-5xl">More than a list of job titles.</h2>
            <p className="mt-5 max-w-lg text-lg leading-8 text-primary-foreground/70">
              A useful direction considers where you are now, how you want to work, and what you are willing to invest in your growth.
            </p>
            <Link to="/assessment" className="mt-8 inline-flex items-center gap-2 rounded-full bg-accent px-6 py-3.5 text-sm font-semibold text-accent-foreground transition-transform hover:-translate-y-0.5">
              Build my career directions <ArrowUpRight className="h-4 w-4" aria-hidden="true" />
            </Link>
          </div>
          <div className="grid gap-4 sm:grid-cols-2">
            {[
              ["Education & experience", "Start from your real background, not an ideal résumé."],
              ["Interests & strengths", "Focus on fields that connect with what you enjoy and do well."],
              ["Salary & lifestyle goals", "Name the future you want without treating a goal as a guarantee."],
              ["Training & certification", "See options that fit your budget and willingness to certify."],
            ].map(([title, text]) => (
              <div key={title} className="rounded-2xl border border-primary-foreground/15 bg-primary-foreground/5 p-6">
                <BookOpen className="h-5 w-5 text-accent" aria-hidden="true" />
                <h3 className="mt-4 font-semibold">{title}</h3>
                <p className="mt-2 text-sm leading-6 text-primary-foreground/65">{text}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      <section id="membership" className="scroll-mt-24 py-20 sm:py-24">
        <div className="mx-auto max-w-7xl px-5 sm:px-8 lg:px-10">
          <div className="mx-auto max-w-2xl text-center">
            <p className="text-xs font-semibold uppercase tracking-[0.2em] text-accent-foreground">Membership</p>
            <h2 className="mt-4 font-display text-4xl font-medium tracking-tight sm:text-5xl">Start free. Grow when you’re ready.</h2>
            <p className="mt-5 text-lg leading-8 text-muted-foreground">The assessment is available now. Paid memberships are planned and are not yet accepting payment.</p>
          </div>
          <div className="mt-12 grid gap-5 lg:grid-cols-3">
            {plans.map((plan) => (
              <article key={plan.name} className={`flex flex-col rounded-3xl border p-7 ${plan.available ? "border-accent bg-card shadow-xl" : "border-border bg-card"}`}>
                <div className="flex items-center justify-between gap-4">
                  <h3 className="font-display text-2xl font-semibold">{plan.name}</h3>
                  {plan.available && <span className="rounded-full bg-secondary px-3 py-1 text-xs font-semibold text-secondary-foreground">Available now</span>}
                </div>
                <p className="mt-6 font-display text-3xl font-semibold text-foreground">{plan.price}</p>
                <p className="mt-2 text-sm text-muted-foreground">{plan.note}</p>
                <ul className="mt-7 flex-1 space-y-3">
                  {plan.features.map((feature) => (
                    <li key={feature} className="flex gap-3 text-sm leading-6 text-muted-foreground">
                      <Check className="mt-1 h-4 w-4 shrink-0 text-accent-foreground" aria-hidden="true" /> {feature}
                    </li>
                  ))}
                </ul>
                {plan.available ? (
                  <Link to="/assessment" className="mt-8 inline-flex items-center justify-center gap-2 rounded-full bg-primary px-5 py-3.5 text-sm font-semibold text-primary-foreground">
                    Start for free <ArrowRight className="h-4 w-4" aria-hidden="true" />
                  </Link>
                ) : (
                  <button type="button" disabled className="mt-8 cursor-not-allowed rounded-full border border-border px-5 py-3.5 text-sm font-semibold text-muted-foreground opacity-70">
                    Not yet available
                  </button>
                )}
              </article>
            ))}
          </div>
        </div>
      </section>

      <section className="border-y border-border bg-secondary/60 py-20 sm:py-24">
        <div className="mx-auto max-w-7xl px-5 sm:px-8 lg:px-10">
          <div className="flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
            <div>
              <p className="text-xs font-semibold uppercase tracking-[0.2em] text-accent-foreground">What the experience can feel like</p>
              <h2 className="mt-4 font-display text-4xl font-medium tracking-tight sm:text-5xl">Sample member stories</h2>
            </div>
            <p className="max-w-sm text-sm leading-6 text-muted-foreground">Clearly labeled sample content for layout illustration — these are not real customer reviews.</p>
          </div>
          <div className="mt-10 grid gap-5 md:grid-cols-3">
            {sampleTestimonials.map((testimonial) => (
              <figure key={testimonial.name} className="rounded-3xl border border-border bg-card p-7">
                <Quote className="h-7 w-7 text-accent" aria-hidden="true" />
                <blockquote className="mt-5 font-display text-xl leading-8 text-card-foreground">“{testimonial.quote}”</blockquote>
                <figcaption className="mt-6 border-t border-border pt-4">
                  <p className="text-sm font-semibold text-foreground">{testimonial.name}</p>
                  <p className="mt-1 text-xs uppercase tracking-wide text-muted-foreground">{testimonial.detail}</p>
                </figcaption>
              </figure>
            ))}
          </div>
        </div>
      </section>
