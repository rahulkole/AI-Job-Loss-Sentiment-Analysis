# AI-Driven Job Loss Sentiment Analysis (Reddit, 2025)

## Overview
This project analyzes public sentiment surrounding **AI-driven job displacement** by examining Reddit posts and comments from January to September 2025.  
Using sentiment analysis frameworks in R, the study captures both surface-level polarity and deeper emotional signals such as fear, sadness, and trust,giving insights into how public anxiety evolves in response to real-world AI adoption and layoff events.

## Motivation
The rapid adoption of AI in corporate workplaces has shifted public discourse from optimism about productivity gains to growing concern over job security. In 2025, large-scale layoffs and automation announcements intensified this shift, making AI-related job loss a central topic of online discussion.

Understanding these perceptions is important for:
- Policymakers shaping labor and AI regulation  
- Companies managing AI adoption responsibly  
- Researchers studying the socio-economic impacts of automation  

Social media platforms—particularly Reddit—offer an unfiltered, real-time view of public emotion, making them a valuable data source for sentiment analysis.

## Research Questions
**RQ1:** How frequently do fear, trust, and sadness appear in Reddit discussions about AI-related job loss?

**RQ2:**
- How do these emotions and sentiments evolve over time?
- Are there detectable emotional spikes linked to real-world AI or layoff events?
- How do sentiments vary across different subreddits?

## Data
- **Source:** Reddit  
- **Subreddits:** r/AI, r/Technology, r/jobs, r/AGI, r/Layoffs, and related communities  
- **Time Period:** January – September 2025  
- **Observations:** ~34,000 posts and comments  
- **Language:** English  

Data were scraped using **PRAW (Python Reddit API Wrapper)** and preprocessed in **R**.  
Preprocessing steps included text normalization, stop-word removal, tokenization, and score normalization.

## Methodology
A progressive, multi-method sentiment analysis was implemented.

### 1. Word-Level (Lexicon-Based)
- **Bing Lexicon:** Binary polarity (positive / negative) for baseline sentiment trends  
- **NRC Lexicon:** Emotion-level classification (fear, sadness, trust, anticipation, etc.) to directly address RQ1  

### 2. Post-Level (Context-Aware)
- **sentimentr:** Computes average sentiment scores per post while preserving sentence-level context, reducing isolated word bias  

### 3. Hybrid & Boosted Hybrid Models
- Combined post-level sentiment scores with NRC emotion counts  
- Applied asymmetric thresholds and emotion-weighted penalties  
- Introduced **negative bigram amplification** (e.g., *“job loss”*, *“AI replace”*) to better surface anxiety-driven discourse  

This stepwise refinement reduces positive bias and improves alignment with real-world AI and layoff events.

## Key Findings
- **Fear and sadness dominate** AI job-loss discussions, representing the largest share of emotional expressions  
- Word-level methods capture volume trends but lack contextual nuance  
- Basic post-level sentiment analysis shows a **positive bias**, flattening many anxious posts into neutral or positive categories  
- The boosted hybrid model classifies approximately **65% of posts as negative**, aligning closely with major layoff announcements and AI deployment events  
- Strong **subreddit-level differences** exist: employment- and layoff-focused communities exhibit significantly higher negativity than general technology forums  

## Tools & Technologies
- **R**  
- **tidyverse, tidytext, sentimentr**
- **PRAW (Python)** for Reddit data collection  
- **ggplot2** for visualization  

## Outputs
- 📄 Fully reproducible analytical report (`.qmd`)   
- 📊 Visualizations of sentiment distributions, emotional trends, and subreddit comparisons  
- 📈 Hybrid sentiment classification results  


## Limitations & Future Work
**Limitations**
- Analysis limited to 2025 due to Reddit API constraints  
- Lexicon-based methods may miss sarcasm, slang, or implicit sentiment  
- English-language posts only  

**Future Work**
- Transformer-based sentiment models (e.g., BERT)  
- Event-study designs linking sentiment spikes to specific announcements  
- Cross-platform comparisons (e.g., Reddit vs. X/Twitter)  
- Multilingual sentiment analysis  

## License
This project is released under the **MIT License**.
