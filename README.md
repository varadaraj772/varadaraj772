<h1 align="center">Varadaraj</h1>
<h3 align="center">Building things because.....I can't leave ideas alone 😌</h3>

<p align="left"> <img src="https://komarev.com/ghpvc/?username=varadaraj772&label=Profile%20views&color=0e75b6&style=flat" alt="varadaraj772" /> </p>

PyTorch, MLX, TensorFlow, Hugging Face, Transformers, LoRA, QLoRA, PEFT, RAG, embeddings, MCP, evals, Python, FastAPI, Node, PostgreSQL, MongoDB, Redis, React, React Native, Next.js, TypeScript, Swift, SwiftUI, Kotlin, Docker, Jenkins, GitHub Actions, Cloudflare, Linux, GCP, Vercel, SEO, AEO, LLMO... and probably a few things I've already forgotten.

🫢 Nobody actually wants a stack this big, but apparently in the AI era you're expected to know everything from LoRA fine-tuning to mobile apps, full-stack development to cloud infrastructure, and SEO to AEO. Otherwise, you're waiting on someone else and still getting called unproductive.

**If you read all of that, thank you. I'm equally concerned and impressed.**

I spend a questionable amount of time researching things, going down rabbit holes, questioning how things work, and exploring ideas that probably didn't need this much attention. I like looking beyond the obvious approach, experimenting with different ways to solve problems, and occasionally building something just to see if it can be done better.

I throw DeepSeek, GLM, Hy, Sonnet, GPT-Luna, and Gemini-Hydrogen at different problems, switch between them more often than I'd like to admit, and occasionally watch them produce something so confidently wrong that I start questioning the entire field.

Astra and Fable are better than everything above. They also cost over 100x what "Chinese open-source" models like DeepSeek and GLM cost. You know, the ones everyone loves to sideline and write think-pieces about until they check their own API bill.

**Turns out my cheapest and smartest model is still my own brain. Think more, pay less.**

Normal people maintain Snapstreaks. I maintain GitHub streaks. Mostly because I'm chronically online on X and Reddit, watching cracked 19-year-olds ship absurd things over a weekend. I get weirdly inspired, spiral into mild existential dread about my own skill issues, spend twenty minutes dissociating on Instagram Reels, and eventually open the terminal again. It's a system. A deeply questionable one, but a system.

- 🌐 [varada.me](https://varada.me) - My website. A rather incomplete record of what I've built. Plenty of private projects, client work, and things I haven't bothered adding yet. So don't mind the occasional broken or outdated page.
- ✍️ [medium.com/@varadaraj277](https://medium.com/@varadaraj277) - used to write regularly for a few dollars. Now I only post when I have free time or something I badly want to get off my chest.
- 📬 [create@varada.me](mailto:create@varada.me) - I actually read this.
- 📷 [pix.varada.me](https://pix.varada.me) -proof I occasionally step away from the terminal and point a camera at something other than a screen.


<h3 align="left">Find me:</h3>
<div align="left"> <a href="https://www.linkedin.com/in/varada-raj/" target="_blank"> <img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=varad-raj&color=0077B5&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="linkedin logo"  /> </a> <a href="https://medium.com/@varadaraj277" target="_blank"> <img src="https://img.shields.io/static/v1?message=Medium&logo=medium&label=@varadaraj277&color=12100E&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="medium logo"  /> </a> <a href="https://www.instagram.com/varadapix/" target="_blank"> <img src="https://img.shields.io/static/v1?message=Instagram&logo=instagram&label=varadapix&color=E4405F&logoColor=white&labelColor=&style=for-the-badge" height="25" alt="instagram logo"  /> </a> </div>
<hr>

<h3 align="left">Sooooo what ends up on here</h3>

I build constantly. Most of it rots quietly on my laptops, and half of what actually makes it here probably looks silly or like a massive waste of time. Some of it is research, some of it is me getting annoyed at a problem that probably didn't need solving, and some of it is just me refusing to use an existing tool. Either way, these are the open-source byproducts that survived. Fork them, gut them, slap your name on them, I really do not care.

- **[neuron-subspace](https://github.com/varadaraj772/neuron-subspace)** - cut open four instruction models with frozen weights, forward hooks, and matched harmful/benign prompts to investigate where refusal actually lives. My first research paper, currently under review at JMLR. Now I wait for reviewers to decide whether I cooked or need to go back to the kitchen. → [paper](https://github.com/varadaraj772/neuron-subspace/blob/main/paper/main.pdf)

- **[drydock](https://github.com/varadaraj772/drydock)** - a self-hosted PaaS in one Go binary. Blue/green deploys, Caddy routing, SQLite, encrypted secrets, automatic crash rollback, and an MCP server for deployments. Measured at ~17.5 MiB idle RSS with 0 OOM kills on a 955 MiB VPS, and tested with 300+ Go tests under the race detector. → [website](https://drydock.varada.me) · [repo](https://github.com/varadaraj772/drydock)

- **[ast-squeeze-mcp](https://github.com/varadaraj772/ast-squeeze-mcp)** - feeding coding agents the entire codebase and hoping they find the relevant function is certainly one approach. This one uses AST parsing, symbol indexing, and import resolution to give them the code they actually need. On a 500-query benchmark, Recall@5 went from 0.308 to 0.616 while average returned tokens dropped 75.77%. → [repo](https://github.com/varadaraj772/ast-squeeze-mcp)

- **[toolpath-eval](https://github.com/varadaraj772/toolpath-eval)** - because apparently getting an LLM to call the right tool, with the right arguments, in the right order, without entering an infinite loop is still an unsolved problem. A deterministic regression harness for tool-calling agents, with offline scenarios and no paid API keys required. 180 tests, 91% coverage, and a fault-injection benchmark that drops 15/15 passing scenarios to 9/15. → [repo](https://github.com/varadaraj772/toolpath-eval)

- **[engram-lm](https://github.com/varadaraj772/engram-lm)** - local-first retrieval and grounded Q&A for codebases and technical documents. Lexical search, optional semantic retrieval, AST-aware resolution, and citations. Comes with a CLI, HTTP API, and MCP server, because apparently one interface is never enough. Benchmark on 102 files and 3,003 chunks: 0.925 Recall@5, 0.975 Recall@8 and 3.67 ms mean latency. → [repo](https://github.com/varadaraj772/engram-lm)

- **[pixoshot](https://github.com/varadaraj772/pixoshot)** - an open-source AI product-photo studio that turns raw product shots into marketplace-ready images. Bring your own keys for Gemini, OpenAI, FLUX and other providers, with presets, masking, SVG layers and compliance checks. Landing page scores 100/100/100/100 on Lighthouse with 0.9s LCP and 0 CLS. → [website](https://pixoshot.vercel.app) · [repo](https://github.com/varadaraj772/pixoshot)

- **[aether](https://github.com/varadaraj772/aether)** - Spotlight, if Spotlight actually understood what you were looking for. Local semantic search for macOS, fully offline. Your files stay on your Mac, where they belong. → [website](https://aether.varada.me)

- **[unslop-ui-blueprint](https://github.com/varadaraj772/unslop-ui-blueprint)** - an agent skill that tries to stop your LLM from generating the exact same purple-gradient SaaS dashboard as everyone else on X. Apparently, telling AI to "make it look good" wasn't a sufficiently detailed design system. → [repo](https://github.com/varadaraj772/unslop-ui-blueprint)

- **[convert-everything](https://www.npmjs.com/package/convert-everything)** - 1,500 unit conversions across 13 categories, zero dependencies, 156 KB. Mostly so I never have to install an entire dependency tree just to convert kilometres to miles. → [npm](https://www.npmjs.com/package/convert-everything)

- **[Muto](https://github.com/varadaraj772/muto)** - taught Android to realise when it's lying flat on a table and behave accordingly. Pure Kotlin, zero tracking, zero bloat. Your phone has enough things spying on it already. → [repo](https://github.com/varadaraj772/muto)

- **[real-time-currency-converter](https://www.npmjs.com/package/real-time-currency-converter)** - 195 currencies backed by two providers, so when one inevitably goes on vacation, the other picks up the shift. → [npm](https://www.npmjs.com/package/real-time-currency-converter)

- **JF** - a fast JSON formatter and validator without banner ads, popups, or telemetry. Truly revolutionary stuff. The bar is apparently underground. → [website](https://jsonformatter.varada.me)

As for the private repos: some of them are my actual products, including OrboMind (AI bot teams workspace) and Vamshio (family and community platforms), and their links are not going in a README. Ask if you really want to know....... The rest never see daylight anyway, though [the graph knows](https://github.com/varadaraj772).
<hr>
<h3 align="left">Yes, you just read half of these above. These icons are a year old, but they look good so they stay:</h3>
<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" height="60" alt="react logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" height="60" alt="fastapi logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/flutter/flutter-original.svg" height="60" alt="flutter logo"  />
  <img width="12" />
  <img src="https://skillicons.dev/icons?i=ts" height="60" alt="typescript logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" height="60" alt="postgresql logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg" height="60" alt="mongodb logo"  />
  <img width="12" />
     <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" height="60" alt="redis logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" height="60" alt="nextjs logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original.svg" height="60" alt="express logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" height="60" alt="docker logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jenkins/jenkins-line.svg" height="60" alt="jenkins logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" height="60" alt="tensorflow logo"  />
  <img width="12" />
   <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-plain.svg" height="60" alt="microsoftsqlserver logo"  />
     <img width="12" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redux/redux-original.svg" height="60" alt="redux logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/figma/figma-original.svg" height="60" alt="figma logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="60" alt="git logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/googlecloud/googlecloud-original.svg" height="60" alt="googlecloud logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" height="60" alt="linux logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/xcode/xcode-original.svg" height="60" alt="xcode logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/dart/dart-original.svg" height="60" alt="dart logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/appwrite/appwrite-original.svg" height="60" alt="appwrite logo"  />
  <img width="12" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/firebase/firebase-plain.svg" height="60" alt="firebase logo"  />
  <img width="12" />
  <img src="https://cdn.simpleicons.org/tailwindcss/06B6D4" height="60" alt="tailwindcss logo"  />
</div>
<hr>
<div align="center" style="display: flex; align-items: center; justify-content: center; gap: 20px;">
  <img height="193" style="border-radius:5px;" src="https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExZGFodWN3NHU3c3cwZmF5dnR0Z2J6d2hlNXhiaWRtNmkwNXlmYmt2MiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/JIX9t2j0ZTN9S/giphy.gif" />
  <img height="200" src="https://github-readme-streak-stats.herokuapp.com/?user=varadaraj772&v=2" />
  
</div>

<hr>

### Blogs posts
<!-- BLOG-POST-LIST:START -->
- [My MCP Server Cut Code-Retrieval Tokens by 76% But In Real Agent Runs, Total Tokens Fell Only 1.86%.](https://pub.towardsai.net/my-mcp-server-cut-code-retrieval-tokens-by-76-but-in-real-agent-runs-total-tokens-fell-only-1-86-9e4c89c43e6d?source=rss-1ac1c6d597f6------2)
- [I Built a Lightweight Self-Hosted PaaS in Go That Idles at ~17.5 MiB RAM](https://medium.com/@varadaraj277/i-built-a-lightweight-self-hosted-paas-in-go-that-idles-at-17-5-mib-ram-af52ad4a8370?source=rss-1ac1c6d597f6------2)
- [Claude Is Smart... But Today It Became Scarily Smart](https://medium.com/@varadaraj277/claude-is-smart-but-today-it-became-scarily-smart-6755717bf8d6?source=rss-1ac1c6d597f6------2)
- [Claude isn’t necessarily smarter than chatgpt. So why do people think it is?](https://medium.com/codetodeploy/claude-isnt-necessarily-smarter-than-chatgpt-so-why-do-people-think-it-is-842dffffd26e?source=rss-1ac1c6d597f6------2)
<!-- BLOG-POST-LIST:END -->
<div align="center" style="width: 100%">
  <a target="_blank" href="https://github-readme-medium-recent-article.vercel.app/medium/@@varadaraj277/0">
    <img style="width: 100%" src="https://github-readme-medium-recent-article.vercel.app/medium/@@varadaraj277/0" alt="Medium post 1"  />
  </a>
  <a target="_blank" href="https://github-readme-medium-recent-article.vercel.app/medium/@@varadaraj277/1">
    <img style="width: 100%" src="https://github-readme-medium-recent-article.vercel.app/medium/@@varadaraj277/1" alt="Medium post 2"  />
  </a>
  <a target="_blank" href="https://github-readme-medium-recent-article.vercel.app/medium/@@varadaraj277/2">
    <img style="width: 100%" src="https://github-readme-medium-recent-article.vercel.app/medium/@@varadaraj277/2" alt="Medium post 3"  />
  </a>
</div>
<br>

<p align="center"><sub>Still scrolling? Go build something, or say hi if you already are.</sub></p>
