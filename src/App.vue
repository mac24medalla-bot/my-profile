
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
    description: 'Quality assurance, testing, and troubleshooting of messaging systems, transactions, and API integrations.',
    tags: ['QA Testing', 'API Testing', 'SQL']
  },
  {
    name: 'Web Application Testing',
    description: 'Testing web application functionality, identifying bugs, validating UI, and ensuring system reliability.',
    tags: ['Manual Testing', 'Regression', 'Bug Tracking']
  },
  {
    name: 'System Development',
    description: 'Experience working with Laravel and Vue.js applications, including debugging and feature development.',
    tags: ['Laravel', 'Vue.js', 'MySQL']
  }
]
</script>

<template>
  <div class="min-h-screen bg-slate-950 text-white">

    <!-- Navigation -->
    <header class="sticky top-0 z-50 border-b border-white/10 bg-slate-950/95 backdrop-blur">
      <nav class="mx-auto flex max-w-6xl items-center justify-between px-6 py-5">

        <a href="#" class="text-xl font-bold text-blue-400">
          MyPortfolio.
        </a>

        <div class="hidden items-center gap-8 md:flex">
          <a href="#about" class="text-slate-300 hover:text-blue-400">About</a>
          <a href="#skills" class="text-slate-300 hover:text-blue-400">Skills</a>
          <a href="#experience" class="text-slate-300 hover:text-blue-400">Experience</a>
          <a href="#projects" class="text-slate-300 hover:text-blue-400">Projects</a>
          <a href="#contact" class="rounded-lg bg-blue-600 px-5 py-2 hover:bg-blue-700">
            Contact Me
          </a>
        </div>

        <button
          @click="menuOpen = !menuOpen"
          class="text-2xl md:hidden"
          aria-label="Toggle navigation"
          :aria-expanded="menuOpen"
        >
          {{ menuOpen ? '✕' : '☰' }}
        </button>
      </nav>

      <div v-if="menuOpen" class="space-y-4 border-t border-white/10 px-6 py-5 md:hidden">
        <a @click="menuOpen = false" href="#about" class="block">About</a>
        <a @click="menuOpen = false" href="#skills" class="block">Skills</a>
        <a @click="menuOpen = false" href="#experience" class="block">Experience</a>
        <a @click="menuOpen = false" href="#projects" class="block">Projects</a>
        <a @click="menuOpen = false" href="#contact" class="block text-blue-400">Contact Me</a>
      </div>
    </header>

    <!-- Hero -->
    <section class="mx-auto flex min-h-[80vh] max-w-6xl flex-col items-center justify-center gap-12 px-6 py-20 md:flex-row">

      <div class="flex-1 text-center md:text-left">
        <p class="mb-4 font-semibold tracking-widest text-blue-400">
          HELLO, I'M
        </p>

        <h1 class="text-4xl font-extrabold leading-tight sm:text-5xl lg:text-6xl">
          Mark Ariel
          <span class="text-blue-500">Medalla</span>
        </h1>

        <h2 class="mt-5 text-xl font-semibold text-slate-300 sm:text-2xl">
          Software QA Engineer & Technical Support Specialist
        </h2>

        <p class="mt-6 max-w-xl leading-7 text-slate-400">
          Passionate about software quality, problem-solving,
          system reliability, and building better user experiences.
          I enjoy finding solutions and making applications work better.
        </p>

        <div class="mt-8 flex flex-wrap justify-center gap-4 md:justify-start">
          <a href="#projects" class="rounded-lg bg-blue-600 px-6 py-3 font-semibold hover:bg-blue-700">
            View My Work
          </a>

          <a href="#contact" class="rounded-lg border border-slate-600 px-6 py-3 font-semibold hover:bg-slate-800">
            Contact Me
          </a>
        </div>
      </div>

      <div class="flex flex-1 justify-center">
        <div class="flex h-64 w-64 items-center justify-center rounded-full border-4 border-blue-500 bg-slate-800 text-7xl shadow-2xl shadow-blue-500/20 sm:h-80 sm:w-80">
          FM
        </div>
      </div>

    </section>

    <!-- About -->
    <section id="about" class="bg-slate-900 px-6 py-24">
      <div class="mx-auto max-w-6xl">
        <h2 class="text-3xl font-bold sm:text-4xl">
          About <span class="text-blue-400">Me</span>
        </h2>

        <div class="mt-8 max-w-3xl leading-8 text-slate-400">
          I am a Software Quality Assurance Engineer and Technical
          Support Specialist with experience in software testing,
          troubleshooting, database management, and web application
          development.

          <br /><br />

          My goal is to help deliver reliable software by identifying
          issues, improving system functionality, and collaborating
          with development teams.
        </div>
      </div>
    </section>

    <!-- Skills -->
    <section id="skills" class="mx-auto max-w-6xl px-6 py-24">
      <h2 class="text-3xl font-bold sm:text-4xl">
        Technical <span class="text-blue-400">Skills</span>
      </h2>

      <div class="mt-10 grid grid-cols-2 gap-4 sm:grid-cols-3 lg:grid-cols-4">
        <div
          v-for="skill in skills"
          :key="skill"
          class="rounded-xl border border-slate-700 bg-slate-900 p-5 text-center text-sm font-medium text-slate-200 transition hover:-translate-y-1 hover:border-blue-500"
        >
          {{ skill }}
        </div>
      </div>
    </section>

    <!-- Experience -->
    <section id="experience" class="bg-slate-900 px-6 py-24">
      <div class="mx-auto max-w-6xl">
        <h2 class="text-3xl font-bold sm:text-4xl">
          Work <span class="text-blue-400">Experience</span>
        </h2>

        <div class="mt-10 max-w-3xl rounded-xl border border-slate-700 bg-slate-950 p-6 sm:p-8">
          <p class="text-sm font-semibold text-blue-400">
            IT INDUSTRY
          </p>

          <h3 class="mt-3 text-xl font-bold">
            Software QA Engineer & Technical Support Specialist
          </h3>

          <p class="mt-2 text-slate-400">
            ITEXMO
          </p>

          <ul class="mt-6 list-disc space-y-3 pl-5 leading-7 text-slate-400">
            <li>Perform manual and regression testing of web applications.</li>
            <li>Identify, document, and report software bugs.</li>
            <li>Validate API requests, responses, and system integrations.</li>
            <li>Perform SQL queries and database validation.</li>
            <li>Troubleshoot software and technical issues.</li>
            <li>Coordinate with developers to resolve reported issues.</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Projects -->
    <section id="projects" class="mx-auto max-w-6xl px-6 py-24">
      <h2 class="text-3xl font-bold sm:text-4xl">
        My <span class="text-blue-400">Projects</span>
      </h2>

      <div class="mt-10 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
        <article
          v-for="project in projects"
          :key="project.name"
          class="rounded-xl border border-slate-700 bg-slate-900 p-6 transition hover:-translate-y-2 hover:border-blue-500"
        >
          <div class="mb-5 text-3xl text-blue-400">⌘</div>

          <h3 class="text-xl font-bold">
            {{ project.name }}
          </h3>

          <p class="mt-4 text-sm leading-7 text-slate-400">
            {{ project.description }}
          </p>

          <div class="mt-6 flex flex-wrap gap-2">
            <span
              v-for="tag in project.tags"
              :key="tag"
              class="rounded-full bg-blue-500/10 px-3 py-1 text-xs text-blue-400"
            >
              {{ tag }}
            </span>
          </div>
        </article>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="bg-slate-900 px-6 py-24 text-center">
      <h2 class="text-3xl font-bold sm:text-4xl">
        Let's Work <span class="text-blue-400">Together</span>
      </h2>

      <p class="mx-auto mt-5 max-w-xl text-slate-400">
        Interested in working together or discussing a project?
        Feel free to get in touch.
      </p>

      <a
        href="mailto:your-email@example.com"
        class="mt-8 inline-block rounded-lg bg-blue-600 px-8 py-3 font-semibold hover:bg-blue-700"
      >
        Send Me an Email
      </a>
    </section>

    <!-- Footer -->
    <footer class="border-t border-white/10 px-6 py-8 text-center text-sm text-slate-500">
      © 2026 MyPortfolio. All rights reserved.
    </footer>

  </div>
</template>
