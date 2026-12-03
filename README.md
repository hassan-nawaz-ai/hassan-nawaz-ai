<p align="center">
  <img src="banner.png" width="100%">
</p>
# Hi there , I'm Hassan Nawaz

## AI Engineer | BS Artificial Intelligence Student

I am passionate about Artificial Intelligence and enjoy building intelligent applications using Machine Learning and Deep Learning.

---

##  About Me

 BS Artificial Intelligence Student

 AI Engineer

 Currently Learning:
- Machine Learning
- Deep Learning
- Generative AI
- Agentic AI
- PyTorch
- TensorFlow

Goal:
Become a world-class AI Engineer and contribute to Open Source AI projects.

---

## Languages & Tools

- Python
- C++
- Git
- GitHub
- VS Code
- Jupyter Notebook
- PyTorch
- TensorFlow
- OpenCV
- NumPy
- Pandas
- Scikit-learn

---

## Featured Projects

- AI Chatbot
- Smart Attendance System
- Face Recognition System
- Machine Learning Projects
- Deep Learning Projects

---

## Connect With Me

GitHub: https://github.com/hassan-nawaz-ai

Location: Mansehra, Pakistan

---

Thanks for visiting my profile!

name: Advanced GitHub Statistics

# WHEN SHOULD THE WORKFLOW RUN?
on:
  # Automatically run every day at midnight UTC
  schedule:
    - cron: "0 0 * * *"

  # Also allow manual execution
  workflow_dispatch:

# PERMISSION TO SAVE GENERATED FILES
permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest

    steps:
      # STEP 1: Open your repository
      - name: Checkout Repository
        uses: actions/checkout@v7

      # STEP 2: Generate statistics
      - name: Generate GitHub Profile Cards
        uses: seijikohara/profile-cards-action@v0
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}

          # Your GitHub username
          username: hassan-nawaz-ai

          # Statistics to generate
          cards: overview,lifetime,contributions,composition,rhythm,languages

          # Save images inside assets folder
          output-dir: assets

          # Generate both themes
          themes: light,dark

          # Save generated images to GitHub
          commit: true

