<div align="center">

<a href="https://karier.co">
  <img src="https://karier.co/karier-logo.png" alt="Karier.co" height="44" />
</a>

# 🧠 Tech Skills Taxonomy

**An open-source, structured taxonomy of tech skills, canonical slugs, categories, and common aliases — maintained by [Karier.co](https://karier.co).**

[![Format](https://img.shields.io/badge/Format-JSON-0066FF?style=flat-square)](data/skills.json)
[![Skills](https://img.shields.io/badge/Skills-90%2B-10B981?style=flat-square)](data/skills.json)
[![Categories](https://img.shields.io/badge/Categories-10-6366F1?style=flat-square)](data/skills.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-111827?style=flat-square)](LICENSE)

</div>

---

## 💡 About This Dataset

Job descriptions, resumes, and developer profiles use inconsistent naming (`k8s` vs `Kubernetes`, `reactjs` vs `React`, `golang` vs `Go`). This open-source taxonomy provides a **clean, canonical reference** built from real-world job market normalization at **[Karier.co](https://karier.co)**.

### Common Use Cases
- **Resume & Job Description Parsing:** Normalize messy skill mentions into canonical slugs.
- **ATS & Job Matching:** Match candidate skills with employer requirements accurately.
- **Job Market Analytics:** Group and benchmark skill demand across tech domains.
- **NLP & Entity Extraction:** Seed dictionary for named entity recognition pipelines.

---

## 📂 Categories Included

| Category | Examples |
| :--- | :--- |
| `programming_languages` | Python, JavaScript, TypeScript, Go, Rust, Java, C#, C++, SQL |
| `frontend` | React, Next.js, Vue.js, Angular, Svelte, Tailwind CSS, Vite |
| `backend` | Node.js, Django, FastAPI, Spring Boot, .NET, Laravel, GraphQL, gRPC |
| `data_ai` | Machine Learning, LLMs, PyTorch, TensorFlow, LangChain, Spark, dbt, MLOps |
| `cloud_devops` | AWS, GCP, Azure, Docker, Kubernetes, Terraform, Linux, Cloudflare |
| `databases` | PostgreSQL, MySQL, MongoDB, Redis, Elasticsearch, Snowflake, Kafka |
| `mobile` | React Native, Flutter, iOS, Android |
| `cybersecurity` | Cybersecurity, DevSecOps, Penetration Testing, SIEM, IAM |
| `qa_testing` | Playwright, Cypress, Selenium, Jest, pytest |
| `product_design` | Figma, UI/UX Design, Design Systems |

---

## 🚀 Quick Start

### Python
```python
import json, urllib.request

url = "https://raw.githubusercontent.com/karierco/tech-skills-taxonomy/main/data/skills.json"
data = json.loads(urllib.request.urlopen(url).read().decode("utf-8"))

alias_map = {}
for skill in data["skills"]:
    alias_map[skill["slug"]] = skill["name"]
    for alias in skill["aliases"]:
        alias_map[alias.lower()] = skill["name"]

print(alias_map["k8s"])      # Kubernetes
print(alias_map["golang"])   # Go
```

### JavaScript
```js
const res = await fetch(
  "https://raw.githubusercontent.com/karierco/tech-skills-taxonomy/main/data/skills.json"
);
const { skills } = await res.json();
console.log(`Loaded ${skills.length} canonical tech skills.`);
```

---

## 🤝 Contributing & Attribution

Contributions (new skills, aliases, or category refinements) are welcome via Pull Request!

If you use this dataset in a project, blog post, or research paper, attribution is appreciated:
```markdown
Skill taxonomy data by [Karier.co](https://karier.co) (MIT License).
```

---

<div align="center">

**Maintained by [Karier.co](https://karier.co)** — Global Job Search Engine & Career Platform

[Explore Tech Jobs](https://karier.co/jobs) · [Remote Tech Jobs](https://github.com/karierco/remote-tech-jobs) · [AI & ML Jobs](https://github.com/karierco/ai-ml-jobs)

</div>
