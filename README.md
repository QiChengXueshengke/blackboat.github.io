# blackboat.github.io
黑船助手知识网页
import React from "react";
import { motion } from "framer-motion";

// Drop this file into a Next.js or Vite React app.
// Tailwind required. Page is self-contained; images are SVG placeholders.

const Badge = ({ children }: { children: React.ReactNode }) => (
  <span className="inline-flex items-center gap-1 rounded-full border px-2 py-0.5 text-xs font-medium shadow-sm bg-white/60 backdrop-blur border-black/10">
    <span className="h-1.5 w-1.5 rounded-full bg-gradient-to-r from-violet-500 to-fuchsia-500" />
    {children}
  </span>
);

const PrimaryButton = ({ children }: { children: React.ReactNode }) => (
  <button className="group inline-flex items-center justify-center rounded-2xl px-5 py-3 text-sm font-semibold text-white shadow-lg transition active:scale-[.99] bg-gradient-to-r from-violet-600 via-fuchsia-600 to-rose-500 hover:brightness-[1.05]">
    {children}
    <svg className="ml-2 h-4 w-4 transition -translate-x-0 group-hover:translate-x-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
  </button>
);

const GlassCard: React.FC<React.PropsWithChildren<{ className?: string }>> = ({ className = "", children }) => (
  <div className={`rounded-3xl border bg-white/70 backdrop-blur shadow-[0_10px_40px_-10px_rgba(0,0,0,0.25)] border-black/10 ${className}`}>{children}</div>
);

const AppMock = () => (
  <GlassCard className="p-3">
    <div className="flex items-center justify-between rounded-2xl bg-gradient-to-b from-white to-white/70 p-2">
      <div className="flex items-center gap-2">
        <div className="flex gap-1">
          <span className="h-2.5 w-2.5 rounded-full bg-red-400" />
          <span className="h-2.5 w-2.5 rounded-full bg-amber-400" />
          <span className="h-2.5 w-2.5 rounded-full bg-emerald-400" />
        </div>
        <div className="text-xs text-black/50">draftr.app</div>
      </div>
      <Badge>Agency • Portfolio</Badge>
    </div>
    <div className="mt-3 overflow-hidden rounded-2xl border border-black/10">
      {/* hero screenshot placeholder */}
      <div className="grid grid-cols-12 bg-white">
        <aside className="col-span-1 border-r border-black/10 p-3 space-y-2">
          {Array.from({ length: 6 }).map((_, i) => (
            <div key={i} className={`h-6 w-6 rounded-lg ${i===0?"bg-violet-500/90":"bg-black/10"}`} />
          ))}
        </aside>
        <main className="col-span-11 p-6">
          <div className="h-6 w-40 rounded-lg bg-black/10" />
          <div className="mt-4 grid grid-cols-12 gap-6">
            <div className="col-span-7">
              <div className="h-8 w-72 rounded-lg bg-black/10" />
              <div className="mt-2 h-4 w-80 rounded-lg bg-black/10" />
              <div className="mt-6 aspect-[16/9] rounded-xl bg-gradient-to-br from-slate-100 to-slate-200 border border-black/10" />
            </div>
            <div className="col-span-5">
              <div className="h-6 w-24 rounded-lg bg-black/10" />
              <div className="mt-3 space-y-3">
                {Array.from({ length: 6 }).map((_, i) => (
                  <div key={i} className="h-10 rounded-xl bg-black/5 border border-black/10" />
                ))}
              </div>
            </div>
          </div>
        </main>
      </div>
    </div>
  </GlassCard>
);

const PhoneMock = () => (
  <GlassCard className="p-4">
    <div className="rounded-2xl border border-black/10 bg-white/80 p-3">
      <div className="mx-auto h-2 w-12 rounded-full bg-black/10" />
      <div className="mt-3 aspect-[4/5] w-full overflow-hidden rounded-2xl border border-black/10">
        <svg viewBox="0 0 400 500" className="h-full w-full">
          <defs>
            <linearGradient id="g1" x1="0" x2="1">
              <stop offset="0%" stopColor="#8b5cf6" />
              <stop offset="100%" stopColor="#f43f5e" />
            </linearGradient>
          </defs>
          <rect x="0" y="0" width="400" height="500" fill="#f7f7fb" />
          <g transform="translate(200,260)">
            <circle r="110" fill="url(#g1)" opacity="0.9" />
            <circle r="70" fill="#fff" opacity="0.9" />
            <rect x="-35" y="-35" width="70" height="70" rx="14" fill="#111" opacity="0.08" />
          </g>
        </svg>
      </div>
      <div className="mt-3 flex items-center gap-2">
        <div className="h-6 w-6 rounded bg-black/10" />
        <div className="h-4 w-24 rounded bg-black/10" />
      </div>
      <div className="mt-3 grid grid-cols-3 gap-2">
        <div className="h-9 rounded-xl border border-black/10 bg-white" />
        <div className="h-9 rounded-xl border border-black/10 bg-white" />
        <div className="h-9 rounded-xl border border-black/10 bg-white" />
      </div>
    </div>
  </GlassCard>
);

export default function DraftStyleLanding() {
  return (
    <div className="min-h-screen w-full bg-gradient-to-b from-[#f6f3ff] via-[#f5f0ff] to-white text-neutral-900">
      {/* navbar */}
      <header className="sticky top-0 z-40">
        <div className="mx-auto w-full max-w-7xl px-4">
          <div className="flex items-center justify-between py-4">
            <div className="flex items-center gap-2">
              <div className="grid h-8 w-8 place-items-center rounded-xl bg-gradient-to-br from-violet-600 to-fuchsia-500 text-white font-bold">D</div>
              <span className="text-xl font-semibold">Draftr</span>
              <span className="ml-3 hidden items-center gap-2 rounded-full bg-black/5 px-2 py-1 text-xs md:inline-flex">
                <Badge>New</Badge>
                <span className="text-black/60">Beta UI Kit</span>
              </span>
            </div>
            <nav className="hidden gap-6 text-sm text-black/70 md:flex">
              <a className="hover:text-black" href="#">About</a>
              <a className="hover:text-black" href="#">Blog</a>
              <a className="hover:text-black" href="#">Changelog</a>
              <a className="hover:text-black" href="#">Contact</a>
            </nav>
            <div className="flex items-center gap-3">
              <button className="rounded-xl border px-4 py-2 text-sm text-black/70 border-black/10 bg-white/70 backdrop-blur hover:bg-white">Log in</button>
              <PrimaryButton>Get Started — it’s free</PrimaryButton>
            </div>
          </div>
        </div>
      </header>

      {/* hero */}
      <section className="relative">
        <div className="pointer-events-none absolute inset-x-0 -top-32 -z-10 h-80 bg-gradient-to-b from-violet-300/40 via-fuchsia-200/40 to-transparent blur-3xl" />
        <div className="mx-auto max-w-5xl px-4 py-12 text-center md:py-20">
          <motion.h1 initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6 }}
            className="mx-auto max-w-4xl text-5xl font-extrabold leading-tight tracking-tight md:text-6xl">
            Bring ideas to life in <span className="bg-gradient-to-r from-violet-600 via-fuchsia-600 to-rose-500 bg-clip-text text-transparent">just a few clicks.</span>
          </motion.h1>
          <p className="mx-auto mt-4 max-w-2xl text-base text-black/70 md:text-lg">
            Design, prototype, and collaborate in real-time — all in one powerful platform. Elevate your creative process with seamless teamwork and limitless possibilities.
          </p>
          <div className="mt-6 flex items-center justify-center gap-3">
            <PrimaryButton>Start Free</PrimaryButton>
            <button className="rounded-2xl border px-5 py-3 text-sm font-semibold text-black/70 border-black/10 bg-white/70 backdrop-blur hover:bg-white">Watch Demo</button>
          </div>

          {/* showcase */}
          <div className="mt-10 grid grid-cols-1 gap-6 md:grid-cols-3">
            <motion.div initial={{ opacity: 0, y: 8 }} whileInView={{ opacity: 1, y: 0 }} viewport={{ once: true }} transition={{ duration: 0.5 }} className="md:col-span-2">
              <AppMock />
            </motion.div>
            <motion.div initial={{ opacity: 0, y: 14 }} whileInView={{ opacity: 1, y: 0 }} viewport={{ once: true }} transition={{ duration: 0.6, delay: 0.05 }}>
              <PhoneMock />
            </motion.div>
          </div>
        </div>
      </section>

      {/* logos */}
      <section className="mx-auto max-w-6xl px-4 pb-12 md:pb-16">
        <div className="grid grid-cols-2 place-items-center gap-6 rounded-3xl border border-black/10 bg-white/70 p-6 backdrop-blur md:grid-cols-6">
          {['Swiss','KOBE','OnEvent','thxs','oslo.','imprint','Berlin.'].map((l, i)=> (
            <div key={i} className="text-sm font-semibold tracking-wide text-black/50">{l}</div>
          ))}
        </div>
      </section>

      {/* toolkit */}
      <section className="mx-auto max-w-5xl px-4 pb-24 text-center">
        <h2 className="text-3xl font-bold md:text-4xl">The ultimate toolkit for teams</h2>
        <p className="mx-auto mt-3 max-w-2xl text-black/70">
          Components, real-time collaboration, and integrations that help you move from draft to done faster than ever.
        </p>
        <div className="mx-auto mt-8 grid max-w-4xl grid-cols-1 gap-4 md:grid-cols-3">
          {["Real‑time", "Components", "AI Assist"].map((t, i) => (
            <GlassCard key={i} className="p-5 text-left">
              <div className="h-10 w-10 rounded-xl bg-gradient-to-br from-violet-600 to-fuchsia-500" />
              <h3 className="mt-3 text-lg font-semibold">{t}</h3>
              <p className="mt-1 text-sm text-black/70">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla facilisi.</p>
            </GlassCard>
          ))}
        </div>
      </section>

      <footer className="border-t border-black/10 bg-white/60 py-10 text-center text-sm text-black/60">
        © {new Date().getFullYear()} Draftr Inc. All rights reserved.
      </footer>
    </div>
  );
}
