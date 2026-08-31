Sure! Here’s a simple Class 9 educational website about Darwin’s Theory of Evolution. Save it as index.html and open it in a browser.

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Darwin's Theory of Evolution</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      background: #f4f9f4;
      color: #222;
    }

    header {
      background: #176b3a;
      color: white;
      text-align: center;
      padding: 40px 20px;
    }

    header h1 {
      font-size: 2.5rem;
      margin-bottom: 10px;
    }

    header p {
      font-size: 1.1rem;
    }

    nav {
      background: #0e4d2b;
      text-align: center;
      padding: 12px;
      position: sticky;
      top: 0;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin: 0 15px;
      font-weight: bold;
    }

    nav a:hover {
      color: #a8e6b5;
    }

    .container {
      max-width: 1000px;
      margin: auto;
      padding: 30px 20px;
    }

    section {
      background: white;
      margin-bottom: 25px;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.08);
    }

    h2 {
      color: #176b3a;
      margin-bottom: 15px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 15px;
    }

    .card {
      background: #eaf7ed;
      padding: 20px;
      border-left: 5px solid #176b3a;
      border-radius: 8px;
    }

    .card h3 {
      color: #176b3a;
      margin-bottom: 8px;
    }

    .example {
      background: #fff8d8;
      border-left: 5px solid #e0b400;
    }

    footer {
      text-align: center;
      background: #0e4d2b;
      color: white;
      padding: 20px;
      margin-top: 20px;
    }

    button {
      background: #176b3a;
      color: white;
      border: none;
      padding: 12px 20px;
      border-radius: 6px;
      cursor: pointer;
      font-size: 16px;
    }

    button:hover {
      background: #0e4d2b;
    }

    #answer {
      margin-top: 15px;
      font-weight: bold;
      color: #176b3a;
    }
  </style>
</head>

<body>

  <header>
    <h1>Darwin's Theory of Evolution</h1>
    <p>Class 9 Science — Evolution by Natural Selection</p>
  </header>

  <nav>
    <a href="#about">About</a>
    <a href="#points">Main Points</a>
    <a href="#example">Example</a>
    <a href="#quiz">Quiz</a>
  </nav>

  <div class="container">

    <section id="about">
      <h2>What is Darwin's Theory?</h2>
      <p>
        Charles Darwin proposed the theory of evolution by natural selection.
        According to this theory, organisms with favourable variations have
        a better chance of surviving and reproducing. Over many generations,
        these changes can lead to the evolution of species.
      </p>
    </section>

    <section id="points">
      <h2>Main Points of Darwin's Theory</h2>

      <div class="cards">

        <div class="card">
          <h3>1. Variation</h3>
          <p>
            Individuals of the same species have differences or variations
            among them.
          </p>
        </div>

        <div class="card">
          <h3>2. Overproduction</h3>
          <p>
            Organisms produce more offspring than can survive.
          </p>
        </div>

        <div class="card">
          <h3>3. Struggle for Existence</h3>
          <p>
            Organisms compete for food, shelter, space and other resources.
          </p>
        </div>

        <div class="card">
          <h3>4. Survival of the Fittest</h3>
          <p>
            Organisms with favourable variations are more likely to survive
            and reproduce.
          </p>
        </div>

        <div class="card">
          <h3>5. Natural Selection</h3>
          <p>
            Nature favours organisms that are better adapted to their
            environment.
          </p>
        </div>

        <div class="card">
          <h3>6. Evolution</h3>
          <p>
            Useful variations accumulate over generations and may result
            in the formation of new species.
          </p>
        </div>

      </div>
    </section>

    <section id="example" class="example">
      <h2>Example: Giraffes</h2>

      <p>
        Imagine that some giraffes had slightly longer necks than others.
        They could reach leaves higher in trees and therefore had a better
        chance of getting food. They were more likely to survive and reproduce.
        Over many generations, this could contribute to the evolution of
        long-necked giraffes.
      </p>
    </section>

    <section id="quiz">
      <h2>Quick Quiz</h2>

      <p><strong>Who proposed the theory of evolution by natural selection?</strong></p>

      <br>

      <button onclick="showAnswer()">Show Answer</button>

      <p id="answer"></p>
    </section>

  </div>

  <footer>
    <p>© 2026 Class 9 Science Website | Darwin's Theory of Evolution</p>
  </footer>

  <script>
    function showAnswer() {
      document.getElementById("answer").textContent =
        "Answer: Charles Darwin";
    }
  </script>

</body>
</html>