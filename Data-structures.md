# Case

```javascript

cases =
[
  {
   caseId: number, //automatically created
   routines:
    {
      web: boolean, //tickbox
      mc: boolean, //tickbox
      tb: boolean, //tickbox
      nc: boolean, //tickbox
      police: boolean, //tickbox
      pc: boolean, //tickbox
      sp: boolean, //tickbox
      info: boolean, //tickbox
      referral: boolean, //tickbox
      area: string, //tickbox
      code: string, //tickbox
      operation: string, //tickbox
    },
   contacts:
    [
      {
        name: string, //textfield
        email: string, //textfield
        phoneNumber: string, //textfield
      }
    ],
   notes:
    [
     {
       dateCreated: datetime, //automatically created
       username: string, //automatically created
       nodeTitle: string, //textfield
       nodeBody: string, //textarea
     },
     {
       dateCreated: datetime, //automatically created
       username: string, //automatically created
       nodeTitle: string, //textfield
       nodeBody: string, //textarea
     },
    ]
  },
]

```

# Task

```javascript

tasks =
[
  {
    taskId: number, //automatically created
    dateCreated: datetime, //automatically created
    username: string, //automatically created
    caseID: string, //call to case list to create dropdown or can be left blank
    dueDate: date, //calendar user input
    taskTitle: string, //textfield
    taskBody: string, //textarea
  }
]

```