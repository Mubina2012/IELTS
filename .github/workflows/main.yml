
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IELTS | Learning Platform</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f5f7fb;
  color: #17243c;
}

header {
  background: #101e38;
  color: white;
  padding: 22px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 25px;
  font-weight: bold;
  letter-spacing: 1px;
}

.logo span {
  color: #75a7ff;
}

header nav a {
  color: #dce5f5;
  text-decoration: none;
  margin-left: 22px;
  font-size: 14px;
}

.container {
  max-width: 1150px;
  margin: 40px auto;
  padding: 0 22px;
}

.welcome {
  background: linear-gradient(120deg, #14294d, #28569a);
  color: white;
  border-radius: 18px;
  padding: 38px;
  margin-bottom: 30px;
}

.welcome h1 {
  font-size: 32px;
  margin-bottom: 12px;
}

.welcome p {
  color: #d5e3f8;
  line-height: 1.7;
}

.button {
  background: #ffffff;
  color: #193b70;
  border: none;
  padding: 12px 22px;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 22px;
}

h2 {
  margin-bottom: 20px;
  font-size: 22px;
}

.stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
  margin-bottom: 35px;
}

.stat, .card {
  background: white;
  border-radius: 14px;
  padding: 23px;
  box-shadow: 0 3px 15px rgba(20,40,80,.05);
}

.stat p {
  color: #77849a;
  font-size: 14px;
  margin-bottom: 12px;
}

.stat h3 {
  font-size: 27px;
  color: #234e91;
}

.courses {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-bottom: 35px;
}

.card {
  transition: .2s;
  border: 1px solid #edf0f5;
}

.card:hover {
  transform: translateY(-4px);
}

.icon {
  font-size: 30px;
  margin-bottom: 16px;
}

.card h3 {
  margin-bottom: 10px;
}

.card p {
  color: #77849a;
  font-size: 14px;
  line-height: 1.6;
}

.card button {
  margin-top: 18px;
  padding: 10px 16px;
  background: #edf3ff;
  color: #28569a;
  border: none;
  border-radius: 7px;
  cursor: pointer;
  font-weight: bold;
}

.card button:hover {
  background: #dce8ff;
}

.progress {
  background: white;
  padding: 25px;
  border-radius: 14px;
  margin-bottom: 35px;
}

.bar {
  height: 10px;
  background: #e8edf5;
  border-radius: 10px;
  margin-top: 15px;
  overflow: hidden;
}

.bar div {
  width: 65%;
  height: 100%;
  background: #3979d6;
  border-radius: 10px;
}

footer {
  text-align: center;
  padding: 25px;
  color: #8490a3;
  font-size: 13px;
}

#message {
  margin-top: 20px;
  padding: 18px;
  background: #eaf1ff;
  border-radius: 10px;
  display: none;
  line-height: 1.6;
}

@media(max-width: 750px) {
  header {
    flex-direction: column;
    gap: 18px;
  }

  header nav a {
    margin: 0 7px;
  }

  .courses {
    grid-template-columns: repeat(2, 1fr);
  }

  .stats {
    grid-template-columns: 1fr;
  }

  .welcome h1 {
    font-size: 25px;
  }
}

@media(max-width: 480px) {
  .courses {
    grid-template-columns: 1fr;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">IELTS<span>.</span></div>
  <nav>
    <a href="#home">Home</a>
    <a href="#courses">Courses</a>
    <a href="#progress">Progress</a>
  </nav>
</header>

<main class="container" id="home">

  <section class="welcome">
    <h1>Welcome to IELTS Academy</h1>
    <p>
      Your journey towards IELTS success starts here.
      Learn, practise and achieve your target band score
      with a structured learning experience.
    </p>
    <button class="button" onclick="showMessage('Welcome! Your IELTS learning journey starts today.')">
      Start Learning →
    </button>
  </section>

  <h2>Your Learning Overview</h2>

  <section class="stats">
    <div class="stat">
      <p>Target Band Score</p>
      <h3>8.0</h3>
    </div>

    <div class="stat">
      <p>Completed Lessons</p>
      <h3>24</h3>
    </div>

    <div class="stat">
      <p>Study Streak</p>
      <h3>7 Days</h3>
    </div>
  </section>

  <h2 id="courses">Explore Learning Sections</h2>

  <section class="courses">

    <div class="card">
      <div class="icon">🎧</div>
      <h3>Listening</h3>
      <p>Improve listening comprehension with IELTS-style practice.</p>
      <button onclick="showMessage('Listening: Practice Sections 1–4 and develop your listening skills.')">Explore →</button>
    </div>

    <div class="card">
      <div class="icon">📖</div>
      <h3>Reading</h3>
      <p>Develop reading speed, comprehension and vocabulary.</p>
      <button onclick="showMessage('Reading: Explore IELTS passages and question types.')">Explore →</button>
    </div>

    <div class="card">
      <div class="icon">✍️</div>
      <h3>Writing</h3>
      <p>Master Academic Task 1 and Task 2 writing techniques.</p>
      <button onclick="showMessage('Writing: Practise Task 1 and Task 2 and develop your writing skills.')">Explore →</button>
    </div>

    <div class="card">
      <div class="icon">🎙️</div>
      <h3>Speaking</h3>
      <p>Practise Parts 1, 2 and 3 with speaking questions.</p>
      <button onclick="showMessage('Speaking: Practise IELTS Speaking Parts 1, 2 and 3.')">Explore →</button>
    </div>

    <div class="card">
      <div class="icon">📚</div>
      <h3>Vocabulary</h3>
      <p>Learn advanced words, collocations and expressions.</p>
      <button onclick="showMessage('Vocabulary: Build your academic and everyday vocabulary.')">Explore →</button>
    </div>

    <div class="card">
      <div class="icon">🧠</div>
      <h3>Grammar</h3>
      <p>Strengthen your grammar through interactive exercises.</p>
      <button onclick="showMessage('Grammar: Practise grammar and improve your accuracy.')">Explore →</button>
    </div>

    <div class="card">
      <div class="icon">📝</div>
      <h3>Mock Tests</h3>
      <p>Prepare with IELTS-style practice tests.</p>
      <button onclick="showMessage('Mock Tests: Full practice tests are coming soon.')">Explore →</button>
    </div>

    <div class="card">
      <div class="icon">📊</div>
      <h3>Progress</h3>
      <p>Monitor your learning journey and achievements.</p>
      <button onclick="showMessage('Progress: Your learning statistics will appear here.')">Explore →</button>
    </div>

  </section>

  <section class="progress" id="progress">
    <h2>Learning Progress</h2>
    <p>Overall learning progress</p>
    <div class="bar">
      <div></div>
    </div>
    <p style="margin-top:12px;color:#77849a;">65% completed</p>
  </section>

  <div id="message"></div>

</main>

<footer>
  © 2026 IELTS Academy. Learn. Practise. Achieve.
</footer>

<script>
function showMessage(message) {
  const box = document.getElementById("message");
  box.textContent = message;
  box.style.display = "block";
  box.scrollIntoView({behavior: "smooth", block: "nearest"});
}
</script>

</body>
</html>
