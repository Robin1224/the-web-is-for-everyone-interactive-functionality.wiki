### Je hebt een website ontworpen en gemaakt met Node, Express en EJS en een REST API

Ik heb een website ontworpen, zoals te zien op bijvoorbeeld de onderstaande schets voor home en details pagina:
![image](https://user-images.githubusercontent.com/81151231/229379767-5f7df6ea-18ba-4507-863f-6975675bb406.png)

De code heb ik gebouwd in Node, wat onder anderen te zien is in de entry file van mijn website:
```node
// Import dependencies
import express from "express"; // import the express module
import dotenv from "dotenv"; // import the dotenv module
import { axiosGet, axiosPost } from "./helpers/axiosWrapper.js";

dotenv.config(); // load environment variables from a .env file

const app = express(); // creating an instance of the express application

app.set("view engine", "ejs"); // setting the view engine to EJS

app.get("/", (request, response) => {
  const url = process.env.API_URL;

  const data = axiosGet(`${process.env.API_URL}/methods`, process.env.LOG_ERRORS).then((data) => {
    console.log(data);
    if (data != "error") {
      response.render('index', data);
    }
  })
});

app.listen(3000, () => { // starting the server and listening on port 3000
  console.log("Server is running on port 3000");
});
```

Daarnaast heb ik gewerkt in EJS, wat bijvoorbeeld te zien is in index.js:

```ejs
<%- include("./partials/head.ejs") %>

<section class="hero">
  <div class="bubble-vthbo">
    <svg></svg>
    <h2>Visual Thinking in het HBO</h2>
  </div>
  <div class="bubble-why">
    <svg></svg>
    <h2>Waarom?</h2>
    <button></button>
  </div>
  <div class="bubble-methods">
    <svg></svg>
    <h2>Methodes</h2>
    <button></button>
  </div>
  <div class="bubble-categories">
    <svg></svg>
    <h2>Welke categorieën zijn er allemaal?</h2>
  </div>
</section>

<section class="categories">
  <ul>
    <% methods.forEach(method => { %>
      <li>
        <h3><%- method.title %></h3>
        <p><%- method.duration %></p>
      </li>
    <% }) %>
  </ul>
</section>

<%- include("./partials/foot.ejs") %>
```

Ook is in deze code te zien hoe ik een REST API heb toegepast om data te tonen.