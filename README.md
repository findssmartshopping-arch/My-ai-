# My-ai-<!DOCTYPE html>
<html>
<head>
  <title>My AI</title>
</head>

<body>

  <h1>🤖 My AI Assistant</h1>

  <p>Welcome to my AI website!</p>

  <input id="question" placeholder="Ask me anything">

  <button onclick="askAI()">Ask AI</button>

  <h3>Answer:</h3>

  <p id="answer">Your AI answer will appear here.</p>

  <script>
    function askAI() {
      let question = document.getElementById("question").value;

      if (question === "") {
        document.getElementById("answer").innerText =
          "Please type a question.";
        return;
      }

      document.getElementById("answer").innerText =
        "You asked: " + question;
    }
  </script>

</body>
</html>
