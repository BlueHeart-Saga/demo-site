
<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const skills = [
  'HTML', 'CSS', 'JavaScript', 'Vue.js',
  'React', 'Node.js', 'Git', 'GitHub'
]

const projects = [
  {
    title: 'Personal Portfolio',
    category: 'Frontend Development',
    description: 'A responsive personal portfolio showcasing my skills, experience and projects.',
    tech: 'Vue.js · CSS · JavaScript',
    number: '01'
  },
  {
    title: 'Task Management App',
    category: 'Web Application',
    description: 'A task management application to organize daily activities and track progress.',
    tech: 'Vue.js · Node.js · MongoDB',
    number: '02'
  },
  {
    title: 'Weather Dashboard',
    category: 'API Integration',
    description: 'A weather dashboard displaying real-time weather information using an API.',
    tech: 'JavaScript · REST API · CSS',
    number: '03'
  }
]
</script>

<template>
  <div class="portfolio">

    <!-- Navigation -->
    <header class="navbar">
      <a href="#" class="brand">PORT<span>FOLIO.</span></a>

      <button class="menu-toggle" @click="menuOpen = !menuOpen">
        {{ menuOpen ? '✕' : '☰' }}
      </button>

      <nav :class="{ active: menuOpen }">
        <a href="#home" @click="menuOpen = false">Home</a>
        <a href="#about" @click="menuOpen = false">About</a>
        <a href="#skills" @click="menuOpen = false">Skills</a>
        <a href="#projects" @click="menuOpen = false">Projects</a>
        <a href="#contact" class="nav-contact" @click="menuOpen = false">
          Contact Me ↗
        </a>
      </nav>
    </header>

    <!-- Hero Section -->
    <main>
      <section id="home" class="hero">
        <div class="hero-content">
          <div class="availability">
            <span class="dot"></span>
            AVAILABLE FOR OPPORTUNITIES
          </div>

          <p class="intro">HELLO, I'M</p>

          <h1>
            Your Name<span>.</span>
          </h1>

          <h2>Frontend Developer & Web Enthusiast</h2>

          <p class="hero-description">
            I create modern, responsive and user-friendly digital
            experiences. Passionate about building websites and
            turning creative ideas into reality.
          </p>

          <div class="hero-actions">
            <a href="#projects" class="primary-btn">Explore My Work ↗</a>
            <a href="#contact" class="secondary-btn">Let's Connect</a>
          </div>

          <div class="social-links">
            <a href="https://github.com/" target="_blank">GitHub ↗</a>
            <a href="https://linkedin.com/" target="_blank">LinkedIn ↗</a>
          </div>
        </div>

        <div class="hero-visual">
          <div class="visual-card">
            <div class="card-top">
              <span>MY PROFILE</span>
              <span>✳</span>
            </div>

            <div class="avatar">
              <span>YN</span>
            </div>

            <h3>Your Name</h3>
            <p>Creative Developer</p>

            <div class="visual-divider"></div>

            <div class="profile-info">
              <span>LOCATION</span>
              <strong>India</strong>
            </div>

            <div class="profile-info">
              <span>FOCUS</span>
              <strong>Web Development</strong>
            </div>

            <div class="profile-info">
              <span>STATUS</span>
              <strong class="green">Open to Work</strong>
            </div>
          </div>

          <div class="floating-tag tag-one">✦ Creative Thinking</div>
          <div class="floating-tag tag-two">&lt; Code /&gt;</div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="section about">
        <div class="section-label">01 / ABOUT ME</div>

        <div class="section-grid">
          <h2>
            Building digital experiences
            <span>with purpose.</span>
          </h2>

          <div>
            <p>
              I am an aspiring web developer who enjoys creating
              beautiful and functional websites. I love learning
              new technologies, solving problems and developing
              solutions that make a difference.
            </p>

            <a href="#contact" class="text-link">
              More about me ↗
            </a>
          </div>
        </div>
      </section>

      <!-- Skills -->
      <section id="skills" class="section skills">
        <div class="section-label">02 / MY EXPERTISE</div>

        <h2>Technologies I work with.</h2>

        <p class="section-description">
          Tools and technologies I use to bring ideas to life.
        </p>

        <div class="skills-grid">
          <div v-for="(skill, index) in skills" :key="skill" class="skill-card">
            <span>0{{ index + 1 }}</span>
            <h3>{{ skill }}</h3>
            <p>Development Skill</p>
          </div>
        </div>
      </section>

      <!-- Projects -->
      <section id="projects" class="section projects">
        <div class="section-label">03 / SELECTED WORK</div>

        <div class="projects-heading">
          <h2>Featured Projects.</h2>
          <span>MY RECENT WORK ↘</span>
        </div>

        <div class="projects-grid">
          <article
            v-for="project in projects"
            :key="project.number"
            class="project-card"
          >
            <div class="project-preview">
              <span>{{ project.number }}</span>
              <div class="preview-symbol">&lt;/&gt;</div>
              <span>WEB PROJECT</span>
            </div>

            <div class="project-details">
              <p class="category">{{ project.category }}</p>
              <h3>{{ project.title }}</h3>
              <p>{{ project.description }}</p>
              <div class="tech-stack">{{ project.tech }}</div>
            </div>
          </article>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="section contact">
        <div class="section-label">04 / GET IN TOUCH</div>

        <h2>Have a project in mind?</h2>
        <h3>Let's build something great together.</h3>

        <a href="mailto:yourmail@example.com" class="primary-btn">
          Get in Touch ↗
        </a>
      </section>
    </main>

    <!-- Footer -->
    <footer class="footer">
      <a href="#" class="brand">PORT<span>FOLIO.</span></a>

      <p>Designed & developed with passion.</p>

      <p>© 2026 Your Name. All rights reserved.</p>
    </footer>

  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@400;500;600;700&display=swap');

:root {
  font-family: 'DM Sans', sans-serif;
  color: #f5f5f5;
  background: #101010;
  scroll-behavior: smooth;
  font-synthesis: none;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-width: 320px;
}

a {
  color: inherit;
  text-decoration: none;
}

.portfolio {
  overflow: hidden;
  background: #101010;
}

.navbar {
  height: 82px;
  padding: 0 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #292929;
}

.brand {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 23px;
  font-weight: 800;
  letter-spacing: -1px;
}

.brand span,
.hero h1 span,
.about h2 span {
  color: #c9ff56;
}

.navbar nav {
  display: flex;
  align-items: center;
  gap: 34px;
}

.navbar nav a {
  font-size: 13px;
  color: #aaa;
  transition: .3s;
}

.navbar nav a:hover {
  color: #c9ff56;
}

.navbar nav .nav-contact {
  padding: 12px 19px;
  border: 1px solid #555;
  border-radius: 30px;
  color: white;
}

.menu-toggle {
  display: none;
}

.hero {
  min-height: 650px;
  padding: 100px 10%;
  display: grid;
  grid-template-columns: 1.15fr .85fr;
  align-items: center;
  gap: 60px;
  background:
    radial-gradient(ellipse at 85% 45%, #26301c 0%, transparent 40%);
}

.availability {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 9px 14px;
  border: 1px solid #373737;
  border-radius: 30px;
  color: #c9ff56;
  font-size: 10px;
  letter-spacing: 1px;
  margin-bottom: 32px;
}

.dot {
  width: 7px;
  height: 7px;
  background: #c9ff56;
  border-radius: 50%;
}

.intro {
  font-size: 13px;
  letter-spacing: 4px;
  color: #aaa;
  margin-bottom: 12px;
}

.hero h1 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: clamp(55px, 7vw, 88px);
  letter-spacing: -5px;
  line-height: 1.05;
}

.hero h2 {
  margin-top: 20px;
  font-size: 19px;
  font-weight: 500;
  color: #c9ff56;
}

.hero-description {
  max-width: 480px;
  margin-top: 20px;
  color: #999;
  line-height: 1.9;
  font-size: 14px;
}

.hero-actions {
  display: flex;
  gap: 15px;
  margin-top: 32px;
  flex-wrap: wrap;
}

.primary-btn,
.secondary-btn {
  display: inline-block;
  padding: 15px 22px;
  border-radius: 5px;
  font-size: 13px;
  font-weight: 700;
  transition: .3s;
}

.primary-btn {
  background: #c9ff56;
  color: #101010;
}

.primary-btn:hover {
  background: white;
  transform: translateY(-3px);
}

.secondary-btn {
  border: 1px solid #555;
}

.secondary-btn:hover {
  border-color: #c9ff56;
  color: #c9ff56;
}

.social-links {
  display: flex;
  gap: 25px;
  margin-top: 42px;
  color: #aaa;
  font-size: 12px;
}

.social-links a:hover {
  color: #c9ff56;
}

.hero-visual {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 410px;
}

.visual-card {
  width: 300px;
  padding: 27px;
  background: #1b1b1b;
  border: 1px solid #3c3c3c;
  border-radius: 15px;
  box-shadow: 0 30px 80px #0008;
}

.card-top,
.profile-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card-top {
  color: #aaa;
  font-size: 10px;
  letter-spacing: 2px;
}

.card-top span:last-child {
  color: #c9ff56;
  font-size: 20px;
}

.avatar {
  width: 105px;
  height: 105px;
  margin: 35px auto 20px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #c9ff56;
  color: #101010;
  font-size: 32px;
  font-weight: 800;
}

.visual-card h3,
.visual-card > p {
  text-align: center;
}

.visual-card h3 {
  font-size: 21px;
}

.visual-card > p {
  color: #999;
  font-size: 12px;
  margin-top: 7px;
}

.visual-divider {
  height: 1px;
  background: #333;
  margin: 25px 0;
}

.profile-info {
  margin-top: 17px;
  font-size: 11px;
}

.profile-info span {
  color: #888;
}

.profile-info strong {
  font-weight: 500;
}

.profile-info .green {
  color: #c9ff56;
}

.floating-tag {
  position: absolute;
  background: #262626;
  padding: 12px 17px;
  border: 1px solid #444;
  border-radius: 7px;
  font-size: 12px;
  box-shadow: 0 10px 30px #0008;
}

.tag-one {
  top: 45px;
  right: 0;
  color: #c9ff56;
}

.tag-two {
  bottom: 45px;
  left: 0;
}

.section {
  padding: 100px 10%;
  border-top: 1px solid #292929;
}

.section-label {
  color: #c9ff56;
  font-size: 11px;
  letter-spacing: 2px;
  margin-bottom: 45px;
}

.section h2 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: clamp(32px, 4vw, 48px);
  letter-spacing: -2px;
}

.section-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 70px;
}

.about h2 {
  max-width: 450px;
  line-height: 1.25;
}

.about p {
  color: #999;
  line-height: 2;
  font-size: 14px;
}

.text-link {
  display: inline-block;
  margin-top: 24px;
  color: #c9ff56;
  font-size: 13px;
}

.skills {
  background: #151515;
}

.section-description {
  color: #888;
  font-size: 14px;
  margin-top: 14px;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 15px;
  margin-top: 45px;
}

.skill-card {
  padding: 25px;
  background: #1d1d1d;
  border: 1px solid #303030;
  border-radius: 8px;
  transition: .3s;
}

.skill-card:hover {
  border-color: #c9ff56;
  transform: translateY(-5px);
}

.skill-card span {
  color: #c9ff56;
  font-size: 11px;
}

.skill-card h3 {
  margin-top: 30px;
  font-size: 18px;
}

.skill-card p {
  margin-top: 8px;
  color: #888;
  font-size: 11px;
}

.projects-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 15px;
}

.projects-heading span {
  color: #999;
  font-size: 10px;
  letter-spacing: 1px;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-top: 45px;
}

.project-card {
  background: #1a1a1a;
  border: 1px solid #303030;
  border-radius: 9px;
  overflow: hidden;
  transition: .3s;
}

.project-card:hover {
  transform: translateY(-6px);
  border-color: #c9ff56;
}

.project-preview {
  height: 190px;
  background: #22291b;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  padding: 20px;
  color: #c9ff56;
  font-size: 10px;
  letter-spacing: 2px;
}

.preview-symbol {
  font-family: monospace;
  font-size: 55px;
  font-weight: 700;
}

.project-details {
  padding: 25px;
}

.category {
  color: #c9ff56;
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.project-details h3 {
  margin-top: 13px;
  font-size: 20px;
}

.project-details > p:not(.category) {
  margin-top: 12px;
  color: #999;
  font-size: 12px;
  line-height: 1.8;
}

.tech-stack {
  margin-top: 20px;
  color: #bbb;
  font-size: 10px;
}

.contact {
  text-align: center;
  background: #191d14;
}

.contact .section-label {
  margin-bottom: 30px;
}

.contact h3 {
  color: #999;
  font-size: 16px;
  font-weight: 400;
  margin-top: 15px;
}

.contact .primary-btn {
  margin-top: 35px;
}

.footer {
  min-height: 110px;
  padding: 30px 8%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
  color: #888;
  font-size: 11px;
}

.footer .brand {
  color: white;
}

@media (max-width: 900px) {
  .hero {
    grid-template-columns: 1fr;
    padding: 80px 8%;
  }

  .hero-visual {
    margin-top: 20px;
  }

  .skills-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .projects-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 600px) {
  .navbar {
    height: 70px;
    padding: 0 6%;
  }

  .menu-toggle {
    display: block;
    background: none;
    border: none;
    color: white;
    font-size: 25px;
    cursor: pointer;
  }

  .navbar nav {
    display: none;
    position: absolute;
    top: 70px;
    left: 0;
    width: 100%;
    z-index: 10;
    padding: 25px;
    background: #1b1b1b;
    flex-direction: column;
    align-items: flex-start;
  }

  .navbar nav.active {
    display: flex;
  }

  .hero {
    padding: 75px 7%;
  }

  .hero h1 {
    letter-spacing: -3px;
  }

  .hero-visual {
    min-height: 370px;
  }

  .visual-card {
    width: 270px;
  }

  .tag-one {
    right: -5px;
  }

  .tag-two {
    left: -5px;
  }

  .section {
    padding: 75px 7%;
  }

  .section-grid {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .skills-grid {
    grid-template-columns: 1fr 1fr;
  }

  .projects-grid {
    grid-template-columns: 1fr;
  }

  .projects-heading {
    align-items: flex-start;
    flex-direction: column;
  }

  .footer {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
