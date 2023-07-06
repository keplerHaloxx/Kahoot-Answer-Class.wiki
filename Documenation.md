<h1>Kahoot Class Documentation</h1>
<p>The <code>Kahoot</code> class represents a Kahoot quiz and provides methods to interact with the quiz data. </p>
<h2>Class Details</h2>
<p>
  <strong>Class:</strong> Kahoot
</p>
<h2>Attributes</h2>
<ul>
  <li>
    <code>uuid</code> (str): The UUID of the Kahoot quiz.
  </li>
  <li>
    <code>data</code> (dict or False): The loaded data of the Kahoot quiz if successful, or False if unsuccessful.
  </li>
</ul>
<h2>Methods</h2>
<h3>
  <code>__init__(self, uuid)</code>
</h3>
<p>Initializes a new instance of the Kahoot class.</p>
<p>
  <strong>Parameters:</strong>
</p>
<ul>
  <li>
    <code>uuid</code> (str): The UUID of the Kahoot quiz.
  </li>
</ul>
<ul>
  <li>
    <code>dict</code>: The loaded data of the Kahoot quiz.
  </li>
</ul>
<h3>
  <code>get_quiz_details(self)</code>
</h3>
<p>Retrieves the details of the Kahoot quiz.</p>
<p>
  <strong>Returns:</strong>
</p>
<ul>
  <li>
    <code>dict</code>: A dictionary containing the following details: <ul>
      <li>
        <code>uuid</code> (str): The UUID of the quiz.
      </li>
      <li>
        <code>creator_username</code> (str): The username of the creator.
      </li>
      <li>
        <code>title</code> (str): The title of the quiz.
      </li>
      <li>
        <code>description</code> (str): The description of the quiz.
      </li>
      <li>
        <code>cover</code> (str): The cover image URL of the quiz.
      </li>
    </ul>
  </li>
</ul>
<h3>
  <code>get_questions(self)</code>
</h3>
<p>Retrieves the questions of the Kahoot quiz.</p>
<p>
  <strong>Returns:</strong>
</p>
<ul>
  <li>
    <code>list</code>: A list of dictionaries representing the questions of the quiz.
  </li>
</ul>
<h3>
  <code>get_question_names(self)</code>
</h3>
<p>Retrieves the names of the questions in the Kahoot quiz.</p>
<p>
  <strong>Returns:</strong>
</p>
<ul>
  <li>
    <code>list</code>: A list of strings representing the names of the questions.
  </li>
</ul>
<h3>
  <code>get_quiz_length(self)</code>
</h3>
<p>Retrieves the number of questions in the Kahoot quiz.</p>
<p>
  <strong>Returns:</strong>
</p>
<ul>
  <li>
    <code>int</code>: The number of questions in the quiz.
  </li>
</ul>
<h3>
  <code>get_question_details(self, question)</code>
</h3>
<p>Retrieves the details of a specific question in the Kahoot quiz.</p>
<p>
  <strong>Parameters:</strong>
</p>
<ul>
  <li>
    <code>question</code> (int): The index of the question.
  </li>
</ul>
<p>
  <strong>Returns:</strong>
</p>
<ul>
  <li>
    <code>dict</code>: A dictionary containing the details of the question.
  </li>
</ul>
<h3>
  <code>get_answer(self, question)</code>
</h3>
<p>Retrieves the answer(s) of a specific question in the Kahoot quiz.</p>
<p>
  <strong>Parameters:</strong>
</p>
<ul>
  <li>
    <code>question</code> (int): The index of the question.
  </li>
</ul>
<p>
  <strong>Returns:</strong>
</p>
<ul>
  <li>
    <code>list</code> or <code>None</code>: A list of answers if the question is not a content question, or <code>None</code> if it is a content question.
  </li>
</ul>
<h3>
  <code>format_question_text(text)</code>
</h3>
<p>Formats the question text by removing unwanted HTML tags and characters.</p>
<p>
  <strong>Parameters:</strong>
</p>
<ul>
  <li>
    <code>text</code> (str): The question text to be formatted.
  </li>
</ul>
<p>
  <strong>Returns:</strong>
</p>
<ul>
  <li>
    <code>str</code>: The formatted question text.
  </li>
</ul>