// Render the project cards from projects-data.js.
const projectGrid = document.getElementById("project-grid");

if (projectGrid && typeof projects !== "undefined") {
  projectGrid.innerHTML = projects.map((project) => `
    <article class="project-card reveal">
      <h3>${project.title}</h3>
      <p>${project.description}</p>
      <div class="tags">
        ${project.technologies.map((technology) => `<span class="tag">${technology}</span>`).join("")}
      </div>
      <div class="project-links">
        <a href="${project.liveUrl}" ${project.liveUrl !== "#" ? 'target="_blank" rel="noopener noreferrer"' : ""}>Live ↗</a>
        <a href="${project.githubUrl}" ${project.githubUrl !== "#" ? 'target="_blank" rel="noopener noreferrer"' : ""}>◉ GitHub</a>
      </div>
    </article>
  `).join("");
}

// Mobile navigation menu.
const menuToggle = document.getElementById("menu-toggle");
const navLinks = document.getElementById("nav-links");

menuToggle?.addEventListener("click", () => {
  const isOpen = navLinks.classList.toggle("open");
  menuToggle.setAttribute("aria-expanded", String(isOpen));
  menuToggle.setAttribute("aria-label", isOpen ? "Close navigation" : "Open navigation");
});

navLinks?.querySelectorAll("a").forEach((link) => {
  link.addEventListener("click", () => {
    navLinks.classList.remove("open");
    menuToggle?.setAttribute("aria-expanded", "false");
  });
});

// Light and dark theme toggle. The selected theme is remembered in this browser.
const themeToggle = document.getElementById("theme-toggle");
const savedTheme = localStorage.getItem("portfolio-theme");

if (savedTheme === "dark") {
  document.body.classList.add("dark");
}

function updateThemeButton() {
  const isDark = document.body.classList.contains("dark");
  themeToggle?.setAttribute("aria-label", isDark ? "Switch to light mode" : "Switch to dark mode");
}

themeToggle?.addEventListener("click", () => {
  document.body.classList.toggle("dark");
  localStorage.setItem(
    "portfolio-theme",
    document.body.classList.contains("dark") ? "dark" : "light"
  );
  updateThemeButton();
});
updateThemeButton();

// Reveal elements gently as they enter the screen.
const revealObserver = new IntersectionObserver((entries, observer) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      entry.target.classList.add("visible");
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.12 });

document.querySelectorAll(".section, .project-card, .contact-card").forEach((element) => {
  element.classList.add("reveal");
  revealObserver.observe(element);
});

// Keep the footer year current.
document.getElementById("year").textContent = new Date().getFullYear();
