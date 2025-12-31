---js
const eleventyNavigation = {
  key: "Resume",
  order: 2
};

---

<link rel="stylesheet" href="/css/resume.css" />

<section class="resume">

  <header class="resume-header">
    <h1>Luana Ritter</h1>
    <p class="role">Backend & DevOps Engineer</p>
    <p class="tagline">
      Distributed systems · Cloud infrastructure · High-scale APIs
    </p>

    <div class="links">
      <a href="mailto:luhyxi@gmail.com">luhyxi@gmail.com</a>
      <span>·</span>
      <a href="https://linkedin.com/in/luana-moreira-ritter" target="_blank">LinkedIn</a>
      <span>·</span>
      <a href="https://github.com/luhyxi" target="_blank">GitHub</a>
    </div>
  </header>

  <section class="resume-section">
    <h2>Experience</h2>

    <article class="job">
      <header>
        <h3>Freelance Engineer</h3>
        <span class="meta">RitterLabs · Jul 2025 – Present</span>
      </header>
      <ul>
        <li>Led a squad of four developers building microservices for a social media automation platform.</li>
        <li>Scaled production systems to <strong>10,000+ daily messages</strong>.</li>
        <li>Designed high-performance services using <strong>Bun + TypeScript</strong>, reaching <strong>30,000+ requests/day</strong>.</li>
      </ul>
    </article>

    <article class="job">
      <header>
        <h3>Software Engineer II</h3>
        <span class="meta">Grupo Casas Bahia · Aug 2025 – Present</span>
      </header>
      <ul>
        <li>Scaled B2C and B2B freight APIs handling <strong>1M+ daily requests</strong>.</li>
        <li>Reduced Kubernetes pod memory usage by <strong>70%</strong> through MongoDB refactors.</li>
        <li>Implemented automated credential rotation with <strong>Delinea Vault</strong>.</li>
        <li>Improved MTTR using structured logs, Grafana dashboards, and centralized tracing.</li>
      </ul>
    </article>

    <article class="job">
      <header>
        <h3>Backend .NET Developer</h3>
        <span class="meta">Mercado Eletrônico · Nov 2023 – Aug 2025</span>
      </header>
      <ul>
        <li>Modernized a B2B financial platform serving <strong>3M+ daily users</strong>.</li>
        <li>Migrated legacy .NET Framework billing to <strong>.NET Core microservices</strong>.</li>
        <li>Achieved <strong>40% faster billing</strong> with gRPC, RabbitMQ, and PostgreSQL.</li>
        <li>Maintained <strong>90%+ test coverage</strong> using xUnit and Moq.</li>
        <li>Optimized 100+ MSSQL queries, cutting response times by <strong>70%</strong>.</li>
      </ul>
    </article>

    <article class="job">
      <header>
        <h3>Embedded Systems Researcher</h3>
        <span class="meta">UFSM · Oct 2023 – Jan 2024</span>
      </header>
      <ul>
        <li>Enhanced ESP32 firmware for real-time population monitoring.</li>
        <li>Improved diagnostic logging, reducing debugging time by <strong>50%</strong>.</li>
        <li>Refactored embedded code using clean design patterns.</li>
      </ul>
    </article>
  </section>

  <section class="resume-section">
    <h2>Education</h2>
    <p>
      <strong>Bachelor’s in Computer Science</strong><br/>
      Estácio de Sá · 2023 – 2027
    </p>
  </section>

  <section class="resume-section">
    <h2>Technical Skills</h2>

    <div class="skills">
      <div>
        <h4>Languages</h4>
        <p>C#, .NET, Python, Go, Bash</p>
      </div>

      <div>
        <h4>Cloud & Infra</h4>
        <p>AWS, Azure, Docker, Kubernetes, Terraform, Linux, Nginx</p>
      </div>

      <div>
        <h4>CI/CD & Observability</h4>
        <p>GitHub Actions, Jenkins, ArgoCD, Grafana, Prometheus, OpenTelemetry</p>
      </div>

      <div>
        <h4>Data & Messaging</h4>
        <p>PostgreSQL, SQL Server, MongoDB, Redis, RabbitMQ, Kafka</p>
      </div>

      <div>
        <h4>Architecture</h4>
        <p>Microservices, DDD, CQRS, Clean Architecture, SOLID</p>
      </div>
    </div>
  </section>

</section>

