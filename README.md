<h1 align="center">Hi, I'm José Reinoso 👋</h1>
<p align="center"><b>Computer Science Student · Cryptography · Network Security · Intelligent Agents</b></p>

---

### 🔬 Research interests

My research interests include **cryptography**, **network security** and **intelligent agents**, and especially the places where they meet: can an AI agent be trusted to make a system more secure?

**🔐 Cryptography:** I learn ciphers by building them and then breaking them. My biggest project so far is an experimental paper on **post-quantum TLS 1.3**: how much slower the handshake gets if HQC replaces ML-KEM, and whether the cost comes from the CPU or the network. I've implemented AES and DES from scratch and attacked them, and I've recovered RSA private keys with Fermat and Pollard's Rho factorization.

**🌐 Network security:** I study how secure systems behave in practice, from client–server communication to wireless networks. I also look at vulnerabilities in real code.

**🤖 Intelligent agents:** I train reinforcement learning agents (Q-learning and Deep Q-Networks), and I measure how much to trust LLM agents that claim they fixed a vulnerability. In my tests, *"I fixed it"* and *"it's actually fixed"* are often two different things.

### 🛠️ Technologies I've worked with

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,mysql,html,css,js,pytorch,opencv,git,github,docker,linux,latex,vscode&perline=7" />
</p>

### ⭐ Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**🏆 Post-Quantum TLS 1.3 (paper)**](https://github.com/gato09sa/tls13-hybrid-hqc-mlkem) | Compares the hybrid key exchanges X25519+HQC and X25519+ML-KEM in TLS 1.3 under emulated RTT and packet loss: 44,800 measured handshakes, a model that splits computation from transport, and all data public. With Daniel Troya | OpenSSL 3.5 · liboqs · netem · Python · Bash |
| [**LLM Vulnerability Repair**](https://github.com/gato09sa/networks-vulnerability-repair) | Measures *false assurance* when LLMs claim to fix vulnerable code, verifying patches with real exploit tests | Python · OpenAI API · Semgrep · Pytest |
| [**RL & DQN Agents**](https://github.com/gato09sa/rl-dqn-project01) | Tabular RL and Deep Q-Networks on CartPole, MountainCar and LunarLander | PyTorch · Gymnasium · W&B |
| [**AES from scratch**](https://github.com/gato09sa/AES-lab) | AES-128/192/256 with no crypto libraries, tested and benchmarked | Python |
| [**DES Cryptanalysis**](https://github.com/gato09sa/des-lab-2) | DES in ECB/CBC modes plus a known-plaintext brute-force attack | Python |
| [**RSA Factorization**](https://github.com/gato09sa/RSA_Factorization) | Breaks small RSA keys with Trial Division, Fermat and Pollard's Rho | Python |
| [**Body-Controlled Snake**](https://github.com/gato09sa/snake-body-control-game) | Snake game played with your body and hand gestures | C++ · MediaPipe · OpenCV |

### 📊 GitHub stats

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=gato09sa&theme=tokyonight&hide_border=true" />
</p>
<p align="center">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=gato09sa&theme=tokyonight" />
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=gato09sa&theme=tokyonight" />
</p>
