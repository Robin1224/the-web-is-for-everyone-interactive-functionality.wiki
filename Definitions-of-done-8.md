⚠️ Deze wiki pagina gaat over sprint 8 - `server-side-rendering`, NIET `the-web-is-for-everyone-interactive-functionality`. <br>
⚠️ Repo sprint 8: https://github.com/Robin1224/server-side-rendering <br>
⚠️ Omdat ik veel heb gemist in deze sprint, zullen veel van de gedragscriteria en definitions of done komen uit de repo en code van `the-web-is-for-everyone-interactive-functionality`

# 📝 Definitions of done

<br>
<br>

## ✅ Je hebt een website ontworpen en gemaakt met Node, Express en EJS en een REST API

Eerst heb ik een website ontwerp geschetst:
![image](https://user-images.githubusercontent.com/81151231/229457168-bdf2a9d5-faf8-419b-83bc-e05d5023e6a3.png)

Vervolgens heb ik Node, Express en EJS gebruikt in combinatie met een REST API, bijvoorbeeld in de server entry file:

```node
// Import dependencies
import express from "express"; // import the express module
import dotenv from "dotenv"; // import the dotenv module
import { axiosGet, axiosPost } from "./helpers/axiosWrapper.js";

dotenv.config(); // load environment variables from a .env file

const app = express(); // creating an instance of the express application

app.set("view engine", "ejs"); // setting the view engine to EJS

app.get("/", (request, response) => {
  const url = process.env.API_URL; // get the api url from the .env file

  // use the axiosGet wrapper helper to perform a get request to the API
  const data = axiosGet(`${process.env.API_URL}/methods`, process.env.LOG_ERRORS).then((data) => {
    // console.log(data);

    // if there wasn't an error, render the page
    if (data != "error") {
      response.render('index', data);
    }
  })
});

app.listen(3000, () => { // starting the server and listening on port 3000
  console.log("Server is running on port 3000");
});
```

<br>
<br>

## ✅ Je website is online gepubliceerd

De website is gepubliceerd via cyclic, en is te vinden op:
https://blushing-gray-firefly.cyclic.app/

<br>
<br>

## ❎ Je hebt je proces bijgehouden in de Wiki

Helaas genoeg heb ik mijn proces niet goed genoeg bijgehouden in de Wiki, wat natuurlijk betekent dat ik bewijslast misgelopen ben. Hier probeer ik in sprint 9 beter op te letten, en meer consistent in te zijn.

<br>
<br>

## ✅ Je toont aan dat je in de analysefase verschillende methoden en technieken hebt ingezet om te inventariseren wat er moet gebeuren

Tijdens de analysefase heb ik meerdere methoden toegepast. Zo hebben we als groep bijvoorbeeld samen met de opdrachtgever gezeten en zijn we via Miro een aantal designs langsgegaan die de opdrachtgever al had gekregen, wat zij ervan vonden, en daarmee kregen wij een idee van hoe de website er uiteindelijk uit zal moeten zien.
![image](https://user-images.githubusercontent.com/81151231/229466164-4ec43594-d3b9-4d10-83a8-e50610d67d67.png)
![image](https://user-images.githubusercontent.com/81151231/229467492-30c359e8-f92d-4fce-a707-58f97fa6c4e2.png)

Daarnaast heb ik voor mezelf de huisstijl goed doorgenomen, waarbij de living styleguide heel handig bleek te zijn.

<br>
<br>

## ✅ Je toont aan dat je in de ontwerpfase verschillende methoden en technieken hebt ingezet die ervoor zorgen dat je precies weet wat je moet bouwen

In de ontwerpfase heb ik vooral veel geschetst, zo heb ik bijvoorbeeld wireframes gemaakt, ontwerpen uitgewerkt, breakdown schetsen getekend en bepaalde lastige layouts systematisch voor mezelf uitgeschetst.

![image](https://user-images.githubusercontent.com/81151231/229469554-dd875a8f-1082-448a-9de6-638ddd91c701.png)
![image](https://user-images.githubusercontent.com/81151231/229470117-2d0f6c5e-7e0c-4115-81f4-2ac2bfd3d881.png)

<br>
<br>

## ❎ Je toont aan dat je in de bouwfase verschillende server-side en client-side methoden en technieken hebt ingezet om het ontwerp te realiseren

Helaas heb ik vanwege tijdnood niet veel client-side methoden en technieken kunnen toepassen. Server-side is dit echter wel gelukt.

Zo heb ik bijvoorbeeld in mijn server entry point de 'dotenv' library gebruikt, wat te zien is in onder anderen de regel <br>
```node
dotenv.config(); // load environment variables from a .env file
```

Ook is in de entry file te zien dat ik twee wrapper functies importeer voor get en post. Deze wrappers staan in een helper file (axiosWrapper.js), en zien er zo uit:

```node
import errorHandler from './errorHandler.js';

// Define a function called axiosGet that takes a url as a parameter
export async function axiosGet(url, flag_logErrors) {
  try {
    // Use axios to make a GET request to the specified url and store the response in a variable called response
    const response = await axios.get(url);
    // Return the data from the response
    return response.data;
  } catch (error) {
    // If there is an error, first check whether or not you should log the error using the flag_logErrors parameter
    if (flag_logErrors) {
      // If you should log the error, simply hand it off to the errorHandler function.
      errorHandler(error);
    }

    // Return the string "error" to indicate that there was an error
    return "error";
  }
};

// Define a function called axiosPost that takes a url and data as parameters
export async function axiosPost(url, data, flag_logErrors) {
  try {
    // Use axios to make a POST request to the specified url with the provided data and store the response in a variable called response
    const response = await axios.post(url, data);
    // Return the data from the response
    return response.data;
  } catch (error) {
    // If there is an error, first check whether or not you should log the error using the flag_logErrors parameter
    if (flag_logErrors) {
      // If you should log the error, simply hand it off to the errorHandler function.
      errorHandler(error);
    }

    // Return the string "error" to indicate that there was an error
    return "error";
  }
};
```

Ook is te zien dat er een flag_logErrors boolean meegegeven kan worden aan de functie. Wanneer dit gelijk is aan true, wordt er weer een andere helper functie aangeroepen -- namelijk errorHandler -- om de error verder af te handelen.

ErrorHandler is een functie die ik heb gemaakt puur om meer te leren over hoe http errors in elkaar zitten. Het is een best simpele functie die checkt wat voor error het ontvangen heeft, en geeft hem vervolgens volledig weer. Uiteindelijk wil ik deze logs overzichtelijker maken, en kleuren toevoegen aan de console output via een npm library.

```node
export default function errorHandler(error) {
  // If the error has a response property, log the data, status, and headers of the response
  if (error.response) {
    console.log(error.response.data);
    console.log(error.response.status);
    console.log(error.response.headers);
  } 
  // If the error has a request property, log the request object
  else if (error.request) {
    console.log(error.request);
  } 
  // If the error does not have a response or request property, log the error message
  else {
    console.log("Error", error.message);
  }
}
```