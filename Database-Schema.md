# Database Schema

```JSON
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "accounts": {
      "type": "object",
      "patternProperties": {
        "^[A-Za-z0-9]{26}$": {
          "type": "object",
          "properties": {
            "barber": {
              "type": "object",
              "properties": {
                "barbershopLocation": {
                  "type": "string"
                },
                "barbershopName": {
                  "type": "string"
                }
              },
              "required": ["barbershopLocation","barbershopName"]
            },
            "description": {
              "type": "string"
            },
            "displayname": {
              "type": "string"
            },
            "fullname": {
              "type": "string"
            },
            "profileimage": {
              "type": "string",
              "format": "uri"
            },
            "posts": {
              "type": "string"
            }
          },
          "required": ["description", "displayname", "fullname", "profileimage","posts"]
        }
      }
    },
    "posts": {
      "type": "object",
      "patternProperties": {
        "^[a-z0-9]{8}-[a-z0-9]{4}-[a-z0-9]{4}-[a-z0-9]{4}-[a-z0-9]{12}$": {
          "type": "object",
          "properties": {
            "user": {
              "type": "string"
            },
            "image": {
              "type": "string",
              "format": "uri"
            },
            "description": {
              "type": "string"
            }
          },
          "required": ["user", "image", "description"]
        }
      }
    },
    "required": ["accounts", "posts"]
  }
}
```

# Description of the Schema

The main layout of the database, as described above, is:

- accounts - an object storing objects determined by a unique ID from the Firebase Authentication
  - barber - an object which exists if an account is created with the "I am a barber" setting
    - barbershopLocation - a string which is the address to the barber shop
    - barbershopName - a string which is the name of the barber shop
  - description - a string which is the description of your profile
  - displayname - a string which is the display name which appears in your profile and posts
  - fullname - a string which is your full name to link your account
  - profileimage - a string which is a Cloudinary link of your selected profile image
  - posts - a string which is a set of unique IDs separated by commas for each post. Thunkable then reads the string and gets the posts
- posts - an object storing objects determined by a unique ID from a UUID generator API
  - user - a string which is the unique ID of the user who posted it
  - image - a string which is a Cloudinary link of your posts image
  - description - a string which is the description you added to your post