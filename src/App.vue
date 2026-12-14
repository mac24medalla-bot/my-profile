
<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const skills = [
  'Manual Testing',
  'Regression Testing',
  'API Testing',
  'Bug Tracking',
  'SQL',
  'Laravel',
  'Vue.js',
  'JavaScript',
  'HTML & CSS',
  'Git & GitLab',
  'Technical Support',
  'Troubleshooting'
]

const projects = [
  {
    name: 'Messaging Platform',
    category: 'QUALITY ASSURANCE',
    description: 'Testing messaging systems, validating API integrations, and troubleshooting transaction issues.',
    tags: ['QA Testing', 'API', 'SQL']
  },
  {
    name: 'Web Application Testing',
    category: 'SOFTWARE TESTING',
    description: 'Testing application functionality, identifying bugs, and ensuring a consistent user experience.',
    tags: ['Manual Testing', 'Regression']
  },
  {
    name: 'System Development',
    category: 'WEB DEVELOPMENT',
    description: 'Working with Laravel and Vue.js applications, including debugging and feature improvements.',
    tags: ['Laravel', 'Vue.js', 'MySQL']
  }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-800">

    <!-- NAVBAR -->
    <header class="sticky top-0 z-50 border-b border-slate-200 bg-white/95 backdrop-blur">
      <nav class="mx-auto flex max-w-6xl items-center justify-between px-6 py-5">

        <a href="#" class="text-xl font-bold tracking-tight text-slate-900">
          My<span class="text-blue-600">Portfolio</span>
        </a>

        <div class="hidden items-center gap-8 text-sm font-medium md:flex">
          <a href="#about" class="text-slate-600 hover:text-blue-600">About</a>
          <a href="#skills" class="text-slate-600 hover:text-blue-600">Skills</a>
          <a href="#experience" class="text-slate-600 hover:text-blue-600">Experience</a>
          <a href="#projects" class="text-slate-600 hover:text-blue-600">Projects</a>
          <a href="#contact"ß
             class="rounded-lg bg-blue-600 px-5 py-2.5 text-white transition hover:bg-blue-700">
            Contact Me
          </a>
        </div>

        <button
          @click="menuOpen = !menuOpen"
          class="rounded-lg border border-slate-200 px-3 py-2 text-xl md:hidden"
          aria-label="Toggle menu"
          :aria-expanded="menuOpen"
        >
          {{ menuOpen ? '✕' : '☰' }}
        </button>
      </nav>

      <div v-if="menuOpen" class="space-y-4 border-t border-slate-100 bg-white px-6 py-5 md:hidden">
        <a @click="menuOpen = false" href="#about" class="block">About</a>
        <a @click="menuOpen = false" href="#skills" class="block">Skills</a>
        <a @click="menuOpen = false" href="#experience" class="block">Experience</a>
        <a @click="menuOpen = false" href="#projects" class="block">Projects</a>
        <a @click="menuOpen = false" href="#contact" class="block font-semibold text-blue-600">Contact Me</a>
      </div>
    </header>

    <!-- HERO -->
    <section class="mx-auto grid min-h-[650px] max-w-6xl items-center gap-12 px-6 py-24 md:grid-cols-2">

      <div>
        <div class="mb-6 inline-flex items-center gap-2 rounded-full bg-blue-50 px-4 py-2 text-sm font-medium text-blue-700">
          <span class="h-2 w-2 rounded-full bg-green-500"></span>
          Ready for New Challenges and Opportunities
        </div>

        <p class="mb-4 text-sm font-semibold uppercase tracking-[0.2em] text-slate-500">
          Hello, I'm
        </p>

        <h1 class="text-5xl font-bold leading-tight tracking-tight text-slate-900 sm:text-6xl">
          Mark Ariel
          <span class="text-blue-600">Medalla Jr.</span>
        </h1>

        <h2 class="mt-5 text-xl font-medium leading-relaxed text-slate-600">
          Software QA Engineer & Technical Support Specialist
        </h2>

        <p class="mt-6 max-w-xl leading-8 text-slate-500">
          Passionate about software quality, problem-solving, and
          building reliable digital experiences. I enjoy identifying
          issues, improving applications, and helping teams deliver
          better software.
        </p>

        <div class="mt-9 flex flex-wrap gap-4">
          <a href="#projects"
             class="rounded-lg bg-blue-600 px-7 py-3 font-semibold text-white shadow-sm transition hover:bg-blue-700">
            View Projects
          </a>

          <a href="#contact"
             class="rounded-lg border border-slate-300 px-7 py-3 font-semibold text-slate-700 transition hover:border-blue-600 hover:text-blue-600">
            Contact Me
          </a>
        </div>
      </div>

<div class="h-72 w-72 mx-auto overflow-hidden rounded-full bg-blue-50 ring-8 ring-slate-50 sm:h-80 sm:w-80">
  <img
    src="/img/mypic.jpeg"
    alt="Profile Picture"
    class="h-full w-full rounded-full object-cover"
  >
</div>

    </section>

    <!-- ABOUT -->
    <section id="about" class="scroll-mt-24 bg-slate-50 px-6 py-24">
      <div class="mx-auto max-w-6xl">
        <p class="text-sm font-semibold uppercase tracking-widest text-blue-600">
          Get to know me
        </p>

        <h2 class="mt-3 text-3xl font-bold text-slate-900 sm:text-4xl">
          About Me
        </h2>

        <p class="mt-7 max-w-3xl text-lg leading-9 text-slate-600">
          I am a Software Quality Assurance Engineer and Technical
          Support Specialist with experience in software testing,
          troubleshooting, database validation, and web application
          development.

          My focus is on delivering reliable software, identifying
          potential issues, and collaborating with development teams
          to improve application performance and user experience.
        </p>
      </div>
    </section>

    <!-- SKILLS -->
    <section id="skills" class="scroll-mt-24 mx-auto max-w-6xl px-6 py-24">
      <p class="text-sm font-semibold uppercase tracking-widest text-blue-600">
        What I work with
      </p>

      <h2 class="mt-3 text-3xl font-bold text-slate-900 sm:text-4xl">
        Technical Skills
      </h2>

      <div class="mt-10 grid grid-cols-2 gap-4 sm:grid-cols-3 lg:grid-cols-4">
        <div
          v-for="skill in skills"
          :key="skill"
          class="rounded-xl border border-slate-200 bg-white p-5 text-center text-sm font-semibold text-slate-700 transition hover:border-blue-300 hover:bg-blue-50"
        >
          {{ skill }}
        </div>
      </div>
    </section>

    <!-- EXPERIENCE -->
    <section id="experience" class="scroll-mt-24 bg-slate-50 px-6 py-24">
      <div class="mx-auto max-w-6xl">
        <p class="text-sm font-semibold uppercase tracking-widest text-blue-600">
          My professional journey
        </p>

        <h2 class="mt-3 text-3xl font-bold text-slate-900 sm:text-4xl">
          Work Experience
        </h2>

        <div class="mt-10 max-w-3xl rounded-xl border border-slate-200 bg-white p-7 shadow-sm sm:p-9">
          <span class="text-sm font-semibold text-blue-600">
            IT INDUSTRY
          </span>

          <h3 class="mt-4 text-xl font-bold text-slate-900">
            Software QA Engineer & Technical Support Specialist
          </h3>

          <p class="mt-2 text-sm font-medium text-slate-500">
            ITEXMO
          </p>

          <ul class="mt-7 space-y-4 text-sm leading-7 text-slate-600">
            <li>• Perform manual and regression testing of web applications.</li>
            <li>• Identify, document, and report software bugs.</li>
            <li>• Validate API requests, responses, and integrations.</li>
            <li>• Perform SQL queries and database validation.</li>
            <li>• Troubleshoot software and technical issues.</li>
            <li>• Collaborate with developers to resolve reported issues.</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- PROJECTS -->
    <section id="projects" class="scroll-mt-24 mx-auto max-w-6xl px-6 py-24">
      <p class="text-sm font-semibold uppercase tracking-widest text-blue-600">
        Selected work
      </p>

      <h2 class="mt-3 text-3xl font-bold text-slate-900 sm:text-4xl">
        Featured Projects
      </h2>

      <div class="mt-10 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
        <article
          v-for="project in projects"
          :key="project.name"
          class="rounded-xl border border-slate-200 bg-white p-7 transition hover:-translate-y-1 hover:border-blue-300 hover:shadow-lg"
        >
          <span class="text-xs font-bold tracking-widest text-blue-600">
            {{ project.category }}
          </span>

          <h3 class="mt-5 text-xl font-bold text-slate-900">
            {{ project.name }}
          </h3>

          <p class="mt-4 text-sm leading-7 text-slate-500">
            {{ project.description }}
          </p>

          <div class="mt-7 flex flex-wrap gap-2">
            <span
              v-for="tag in project.tags"
              :key="tag"
              class="rounded-md bg-slate-100 px-3 py-1.5 text-xs font-medium text-slate-600"
            >
              {{ tag }}
            </span>
          </div>
        </article>
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="scroll-mt-24 bg-slate-50 px-6 py-24 text-center">
      <div class="mx-auto max-w-2xl">
        <p class="text-sm font-semibold uppercase tracking-widest text-blue-600">
          Get in touch
        </p>

        <h2 class="mt-3 text-3xl font-bold text-slate-900 sm:text-4xl">
            Got a Vision?
        <span class="text-blue-600">Let's Bring It to Life.</span>
        </h2>

        <p class="mt-5 leading-8 text-slate-500">
        I'm always happy to connect, exchange ideas, and explore opportunities to create something meaningful.
        </p>

<div class="flex items-center justify-center gap-4">
  <!-- Email Icon -->
  <a
    href="mailto:mac24medalla@gmail.com"
    aria-label="Send me an email"
    class="text-slate-500 transition-colors hover:text-blue-600"
  >
    <svg
      xmlns="http://www.w3.org/2000/svg"
      width="24"
      height="24"
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    >
      <rect x="3" y="5" width="18" height="14" rx="2"/>
      <path d="m3 7 9 6 9-6"/>
    </svg>
  </a>

  <!-- LinkedIn Icon -->
  <a
    href="https://www.linkedin.com/mac-medalla-43b323335?utm_source=share_via&utm_content=profile&utm_medium=member_android"
    target="_blank"
    rel="noopener noreferrer"
    aria-label="Visit my LinkedIn profile"
    class="text-slate-500 transition-colors hover:text-blue-600"
  >
    <svg
      xmlns="http://www.w3.org/2000/svg"
      width="24"
      height="24"
      viewBox="0 0 24 24"
      fill="currentColor"
      class="text-blue-600"
    >
      <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.35V9h3.414v1.561h.049c.476-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 1 1 0-4.124 2.062 2.062 0 0 1 0 4.124zM7.119 20.452H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
    </svg>
  </a>
</div>
      </div>
    </section>

    <!-- FOOTER -->
    <footer class="border-t border-slate-200 bg-white px-6 py-8 text-center text-sm text-slate-500">
      © 2026 Mark Ariel Medalla Jr All rights reserved.
    </footer>

  </div>
</template>
