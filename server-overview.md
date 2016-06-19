Front End
---

The front end is just a single page application. As a user answers questions, ajax calls are made to find follow up questions until the appropriate permit is found.

There is just one stylesheet in plain css.

Backend
---

The backend is an express.js server. It exposes the following api:

### GET `/questions/:question_id`

Returns json for a question and links to further questions

Example `/questions/1`
```js
{
  text: "What kind of construction permit do you need to submit?",
  answers: {
    Commercial: {
      next: 2
    },
    Residential: {
      next: 3
    }
  }
}
```

### GET `/permits/:permit_id`

Returns json for permit information

Example `/permits/1`
```js
{
  pdf: "http://austintexas.gov/sites/default/files/files/Planning/Applications_Forms/Residential_Express_Permit_Application.pdf",
  name: "Residential Express",
  title: "You've qualified for a Residential Express Permit",
  description: "Based on your answers, you've qualified for a residential express permit, because you are doing a simple con struction project that does not involve any structural members or increase square footage of a structure."
}
```

Data
---

So the overall app is based on a decision tree. Each node represents a question and the links represent an answer selected.

Each question node contains:

* Text - The question
* Answers - An object representing the answers

As users select answers, the permit wizard will look up the next question until the permit is found!