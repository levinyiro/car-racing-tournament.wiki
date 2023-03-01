# Entity diagram
![Szakdolgozat](https://user-images.githubusercontent.com/44240562/219971468-952ed811-8206-4844-bedc-559eaf67b2fd.jpg)

# Example JSON
```json
{
  "id": "8357a837-bde0-45da-b756-79971ad1aca2",
  "name": "string",
  "description": "string",
  "isArchived": false,
  "permissions": [
    {
      "id": "087c5087-4fc6-4648-957b-0777f8bb5336",
      "userId": "08db11b0-efd2-425a-88a8-2482bb2efda6",
      "username": "leventenyiro",
      "type": 1
    }
  ],
  "teams": [
    {
      "id": "7166bb30-0e03-4032-adfc-d48e823190ff",
      "name": "string",
      "color": "#123123",
      "drivers": [
        {
          "id": "32dbfd05-564b-4568-82c6-f00475f34c98",
          "name": "Rosberg",
          "realName": "string",
          "number": 2
        },
        {
          "id": "da3d992e-9bb5-4070-9004-ca00c1094727",
          "name": "Hamilton",
          "realName": "string",
          "number": 1
        }
      ],
      "results": [
        {
          "id": "968006e0-2964-4abc-ad4a-289b35ec84b5",
          "position": 5,
          "point": 10,
          "driver": {
            "id": "da3d992e-9bb5-4070-9004-ca00c1094727",
            "name": "Hamilton",
            "realName": "string",
            "number": 1
          },
          "race": {
            "id": "b823efee-d0ab-4b44-bae6-0e07c79c4840",
            "name": "string",
            "dateTime": "2023-02-18T13:10:28.148"
          }
        },
        {
          "id": "ed921e7e-e0c5-4111-894d-c744e2c09e60",
          "position": 5,
          "point": 10,
          "driver": {
            "id": "32dbfd05-564b-4568-82c6-f00475f34c98",
            "name": "Rosberg",
            "realName": "string",
            "number": 2
          },
          "race": {
            "id": "b823efee-d0ab-4b44-bae6-0e07c79c4840",
            "name": "string",
            "dateTime": "2023-02-18T13:10:28.148"
          }
        }
      ]
    }
  ],
  "drivers": [
    {
      "id": "32dbfd05-564b-4568-82c6-f00475f34c98",
      "name": "Rosberg",
      "realName": "string",
      "number": 2,
      "actualTeam": {
        "id": "7166bb30-0e03-4032-adfc-d48e823190ff",
        "name": "string",
        "color": "#123123"
      },
      "results": [
        {
          "id": "ed921e7e-e0c5-4111-894d-c744e2c09e60",
          "position": 5,
          "point": 10,
          "team": {
            "id": "7166bb30-0e03-4032-adfc-d48e823190ff",
            "name": "string",
            "color": "#123123"
          },
          "race": {
            "id": "b823efee-d0ab-4b44-bae6-0e07c79c4840",
            "name": "string",
            "dateTime": "2023-02-18T13:10:28.148"
          }
        }
      ]
    },
    {
      "id": "da3d992e-9bb5-4070-9004-ca00c1094727",
      "name": "Hamilton",
      "realName": "string",
      "number": 1,
      "actualTeam": {
        "id": "7166bb30-0e03-4032-adfc-d48e823190ff",
        "name": "string",
        "color": "#123123"
      },
      "results": [
        {
          "id": "968006e0-2964-4abc-ad4a-289b35ec84b5",
          "position": 5,
          "point": 10,
          "team": {
            "id": "7166bb30-0e03-4032-adfc-d48e823190ff",
            "name": "string",
            "color": "#123123"
          },
          "race": {
            "id": "b823efee-d0ab-4b44-bae6-0e07c79c4840",
            "name": "string",
            "dateTime": "2023-02-18T13:10:28.148"
          }
        }
      ]
    }
  ],
  "races": [
    {
      "id": "b823efee-d0ab-4b44-bae6-0e07c79c4840",
      "name": "string",
      "dateTime": "2023-02-18T13:10:28.148",
      "results": [
        {
          "id": "968006e0-2964-4abc-ad4a-289b35ec84b5",
          "position": 5,
          "point": 10,
          "driver": {
            "id": "da3d992e-9bb5-4070-9004-ca00c1094727",
            "name": "Hamilton",
            "realName": "string",
            "number": 0
          },
          "team": {
            "id": "7166bb30-0e03-4032-adfc-d48e823190ff",
            "name": "string",
            "color": "#123123"
          }
        },
        {
          "id": "ed921e7e-e0c5-4111-894d-c744e2c09e60",
          "position": 5,
          "point": 10,
          "driver": {
            "id": "32dbfd05-564b-4568-82c6-f00475f34c98",
            "name": "Rosberg",
            "realName": "string",
            "number": 0
          },
          "team": {
            "id": "7166bb30-0e03-4032-adfc-d48e823190ff",
            "name": "string",
            "color": "#123123"
          }
        }
      ]
    }
  ]
}
```

# DbContext ModelBuilder bug
Enable-Migrations
Add-Migration InitialCreate (or whatever name that you wish.)
Update-Database
https://stackoverflow.com/questions/51604277/code-first-with-mysql-does-not-create-tables

# Authentication
https://www.youtube.com/watch?v=HGIdAn2h8BA&t=0s
https://github.com/patrickgod/JwtWebApiTutorial