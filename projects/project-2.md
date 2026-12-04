<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Predicting Customer Churn with Random Forests</title>

  <style>
    :root {
      --navy: #172b40;
      --blue: #315d7d;
      --light-blue: #eaf1f7;
      --background: #f4f6f8;
      --white: #ffffff;
      --text: #334155;
      --muted: #64748b;
      --border: #dce4ec;
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      margin: 0;
      font-family: "Segoe UI", Arial, sans-serif;
      background: var(--background);
      color: var(--text);
      line-height: 1.7;
    }

    header {
      background: var(--navy);
      color: var(--white);
      padding: 70px 24px;
    }

    .header-content {
      max-width: 1000px;
      margin: auto;
    }

    .back-link {
      display: inline-block;
      color: #dbe7f2;
      text-decoration: none;
      font-size: 0.95rem;
      font-weight: 600;
      margin-bottom: 25px;
      transition: color 0.2s ease;
    }

    .back-link:hover {
      color: #ffffff;
      text-decoration: underline;
    }

    h1 {
      font-size: clamp(2.5rem, 6vw, 3.8rem);
      margin: 0;
      letter-spacing: -1.5px;
      line-height: 1.2;
      color: #ffffff;
    }

    main {
      max-width: 1050px;
      margin: 40px auto;
      padding: 0 24px;
    }

    section {
      background: var(--white);
      padding: 35px;
      margin-bottom: 25px;
      border: 1px solid var(--border);
      border-radius: 12px;
      box-shadow: 0 4px 15px rgba(23, 43, 64, 0.04);
    }

    h2 {
      color: var(--navy);
      font-size: 1.65rem;
      margin: 0 0 20px;
      padding-bottom: 12px;
      border-bottom: 2px solid var(--light-blue);
    }

    p {
      margin: 8px 0;
      font-size: 1rem;
    }

    .skills {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .skill-tag {
      display: inline-block;
      background: var(--light-blue);
      color: var(--navy);
      padding: 8px 15px;
      border-radius: 6px;
      font-size: 0.9rem;
      font-weight: 500;
      overflow-wrap: anywhere;
    }

    a:focus-visible {
      outline: 3px solid #558bb4;
      outline-offset: 5px;
    }

    @media (max-width: 600px) {
      header {
        padding: 40px 20px;
      }

      h1 {
        font-size: 2.3rem;
      }

      main {
        margin: 25px auto;
        padding: 0 15px;
      }

      section {
        padding: 23px;
      }

      h2 {
        font-size: 1.4rem;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      html {
        scroll-behavior: auto;
      }

      * {
        transition: none !important;
      }
    }
  </style>
</head>

<body>

  <header>
    <div class="header-content">
      <a class="back-link" href="../index.html">
        &larr; Back to my portfolio
      </a>

      <h1>Predicting Customer Churn with Random Forests</h1>
    </div>
  </header>

  <main>

    <section>
      <h2>The Business Question</h2>
      <p>
        Can a random forest predict which SignalBay Wireless
        customers are likely to cancel more accurately than
        a single decision tree?
      </p>
    </section>

    <section>
      <h2>What I Did</h2>
      <p>
        I trained a random forest in Python that combines
        multiple decision trees to predict whether customers
        will stay or leave.
      </p>
    </section>

    <section>
      <h2>What I Found</h2>
      <p>
        Combining multiple decision trees can reduce overfitting
        and improve the accuracy of customer churn predictions.
      </p>
    </section>

    <section>
      <h2>Why It Matters</h2>
      <p>
        Better predictions can help SignalBay Wireless identify
        customers who are likely to cancel, improve customer
        retention and reduce costs.
      </p>
    </section>

    <section>
      <h2>Tools</h2>

      <div class="skills">
        <span class="skill-tag">Python</span>
        <span class="skill-tag">pandas</span>
        <span class="skill-tag">scikit-learn (RandomForestClassifier)</span>
      </div>
    </section>

  </main>

</body>
</html>
