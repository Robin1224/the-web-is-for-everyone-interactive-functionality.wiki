⚠️ Deze wiki pagina gaat over sprint 8 - server-side-rendering, NIET the-web-is-for-everyone-interactive-functionality. <br />
⚠️ Repo sprint 8: https://github.com/Robin1224/server-side-rendering
⚠️ Omdat ik veel heb gemist in deze sprint, zullen veel van de gedragscriteria en definitions of done komen uit de repo en code van the-web-is-for-everyone-interactive-functionality

***
# 📝 Definitions of done

## ✅ Je hebt een website ontworpen en gemaakt met Node, Express en EJS en een REST API

In de code is te zien hoe onder anderen Node, Express en EJS gebruikt zijn in combinatie met een REST API, bijvoorbeeld in de server entry file:

```node
// Import dependencies
import express from "express"; // import the express module
import dotenv from "dotenv"; // import the dotenv module
import { axiosGet, axiosPost } from "./helpers/axiosWrapper.js"; // import the axiosGet and axiosPost functions from the axiosWrapper.js file
import { index } from "./helpers/routes.js"; // import the index callback function from the routes.js file

dotenv.config(); // load environment variables from a .env file

const app = express(); // creating an instance of the express application

app.set("view engine", "ejs"); // setting the view engine to EJS

app.get("/", index); // setting the index route to the index function in the routes.js file;

app.listen(3000, () => { // starting the server and listening on port 3000
  console.log("Server is running on port 3000");
});
```

## ✅  Je website is online gepubliceerd

