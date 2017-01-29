# Introduction to Software Design and Engineering Final Project 
Welcome to the introsde-FinalProject-REST-businessLogic wiki!

Student name: Muhamad Hisyam bin Saimin

Email: muhamad.binsaimin@studenti.unitn.it

￼Business Logic layer receives requests from the client layer and it gets data from the storage layer and processes it to send results back. <br/>

Here in this layer is where it computes and check if whether the keyed in goal value hit the current goal value set in the DB.<br/> 

The module use RESTful service.

**Deployed heroku link :**
>> https://sdebusinesslogichisyam.herokuapp.com

## Below are the service endpoint

###1. GET /introsde/businessLogic/getPersonDetails

This request return the detail of the user along with his health profile information and uses JSON.

>> https://sdebusinesslogichisyam.herokuapp.com/introsde/businessLogic/getPersonDetails


**Example Response**	
```
{
  "idPerson": 1,
  "name": "Matteo",
  "lastname": "Uzomaspallinomarques",
  "birthdate": "1986/05/21",
  "lifeStatus": [
    {
      "measure": "weight",
      "value": "65"
    },
    {
      "measure": "height",
      "value": "1.74"
    },
    {
      "measure": "steps",
      "value": "3333"
    },
    {
      "measure": "water",
      "value": "1"
    },
    {
      "measure": "sleep",
      "value": "5"
    }
  ]
}
```


###2. GET /introsde/businessLogic/getGoals

This request return the list of the goals and their value and uses JSON.

>> https://sdebusinesslogichisyam.herokuapp.com/introsde/businessLogic/getGoals

**Example Response**	
```
 {
    "type": "steps",
    "value": 3000,
    "idGoal": 1
  },
  {
    "type": "water",
    "value": 3,
    "idGoal": 2
  },
  {
    "type": "sleep",
    "value": 8,
    "idGoal": 3
  }
```

###3. GET /introsde/storage/updateHP/1

This request compare the goal value which is set with the user current health profile value and uses JSON.

>> https://sdebusinesslogichisyam.herokuapp.com/introsde/businessLogic/compare/steps

>> https://sdebusinesslogichisyam.herokuapp.com/introsde/businessLogic/compare/sleep

>> https://sdebusinesslogichisyam.herokuapp.com/introsde/businessLogic/compare/water

**Example Response**	
```
 {
  "comparisonInfo": {
    "result": "notOk",
    "goalValue": 8,
    "measure": "sleep",
    "lifeStatusValue": 5
  }
}
```

