# COVIDA Builder API documentation

The base part of the URI path for the games API is `/covida`

The following sections describe each API endpoint.

## Get Most Popular Games

```http
GET /covida/games
```

- Request:

  - Body: none

- Response:

  - Success:

    - Status Code: 200
    - Content-Type: application/json
    - Body:

    ```json
    [
        {
            "id": 3046,
            "name": "Day One: Garry's Incident",
            "rating": 10.0019684170631,
            "rating_count": 5,
            "total_rating": 10.0019684170631,
            "url": "https://www.igdb.com/games/day-one-garry-s-incident"
        },
        ...
    ]
    ```

## Obtain a Specific Game by Name

```http
GET /covida/games/game?game_name=:game_name
```

- Request:

  - Query parameters:
    - game_name - The Game Name

- Response:

  - Success:

    - Status Code: 200
    - Content-Type: application/json
    - Body:

    ```json
    [
        {
            "id": 3046,
            "name": "Day One: Garry's Incident",
            "rating": 10.0019684170631,
            "rating_count": 5,
            "total_rating": 10.0019684170631,
            "url": "https://www.igdb.com/games/day-one-garry-s-incident"
        },
        ...
    ]
    ```

# Manage Group of Favourite Games

## Create Group

```http
POST /covida/groups
```

- Request:
  - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 2,
      "name": "Group1",
      "description": "Best group",
      "games": []
    }
    ```
- Response:

  - Success:

    - Status code: 201
    - Content-Type: application/json
    - Body example:
      ```json
      {
          "id": 2,
          "name": "Group1",
          "description": "Best group",
          "games": []
      }
      ```

## Edit Group

```http
PUT /covida/groups/group?group_id=:group_id
```

- Request:

  - Query parameters:
    - group_id - The group identifier

  - Content-Type: application/json
  - Body:
    ```json
    {
      "name": "group1",
      "description": "description of group 1"
    }
    ```

- Response:

  - Success:

    - Status code: 200
    - Content-Type: application/json
    - Body example:
      ```json
      {
        "group": {
          "id": 1,
          "name": "Joao",
          "description": "Substituição",
          "games": []
      },
        "message": "Group: 1 Successfully Updated"
      }
      ```

## List All Groups

```http
GET /covida/groups
```

- Request:

  - Body: none

- Response:

  - Success:

    - Status code: 200
    - Content-Type: application/json
    - Body:
      ```json
      [
        {
          "id": 1,
          "name": "Joao",
          "description": "Substituição",
          "games": []
        },
        ... 
      ]
      ```

## Get Group Details

```http
GET /covida/groups/group?group_id=:group_id
```

- Request:

  - Query parameters:
    - group_id - The group identifier

  - Content-Type: application/json
  - Body: none

- Response:

  - Success:

    - Status code: 200
    - Content-Type: application/json
    - Body:
      ```json
      {
          "id": 1,
          "name": "group1",
          "description": "description of group 1",
          "games": [
            {
              "id": 26974,
              "name": "Heartbound",
              "rating": 100,
              "rating_count": 7,
             "total_rating": 100,
              "url": "https://www.igdb.com/games/heartbound"
            }
          ...
          ]
      }
      ```

## Add Game to Group

```http
PUT /covida/groups/games?group_id=:group_id&game_name=:game_name
```

- Request:
- Query parameters:
  - group_id- The group identifier
  - game_name - The game identifier

- Content-Type: application/json
- Body: none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
    ```json
    {
        "group":{
              "id": 1,
              "name": "Joao",
              "description": "Substituição",
              "games": [
                {
                  "id": 26974,
                  "name": "Heartbound",
                  "rating": 100,
                  "rating_count": 7,
                  "total_rating": 100,
                  "url": "https://www.igdb.com/games/heartbound"
                }
              ]
          },
        "message": "Game: Heartbound Successfully Added to Group: 1"
    }
    ```

## Remove Game of Group

```http
DELETE /covida/groups/games?group_id=:group_id&game_name=:game_name
```

- Request:

  - Query parameters:
    - group_id - The group identifier
    - game_name - The game identifier

  - Content-Type: application/json
  - Body: none

- Response:

  - Success:

    - Status code: 200
    - Content-Type: application/json
    - Body example:

    ```json
    {
      "group": {
            "id": 1,
            "name": "Joao",
            "description": "Substituição",
            "games": [
              {
                "id": 26974,
                "name": "Heartbound",
                "rating": 100,
                "rating_count": 7,
                "total_rating": 100,
                "url": "https://www.igdb.com/games/heartbound"
              }
            ]
          },
      "message": "Game: Heartbound Successfully Added to Group: 1"
    }
    ```

## Obtain Games from Group With Total Rating between Min and Max

```http
GET /covida/groups/games?group_id=:group_id&min_Rating=:min_Rating&max_Rating=:max_Rating
```

- Request:

  - Query parameters:
    - group_id- The group identifier
    - min_Rating = minimum rating (starting 0)
    - max_Rating = maximum rating (until 100)

  - Content-Type: application/json
  - Body: none

- Response:

  - Success:

    - Status code: 200
    - Content-Type: application/json
    - Body example:

      ```json
      [
        {
          "id": 3046,
          "name": "Day One: Garry's Incident",
          "rating": 10.0019684170631,
          "rating_count": 5,
          "total_rating": 10.0019684170631,
          "url": "https://www.igdb.com/games/day-one-garry-s-incident"
        },
        ...
      ]
      ```

## Delete Group

```http
DELETE /covida/groups?group_id=:group_id
```
- Request:

  - Query parameters:
    - group_id- The group identifier

  - Content-Type: application/json
  - Body: none

- Response:

  - Success:

    - Status code: 200
    - Content-Type: application/json
    - Body example:

      ```json
        Message: "Successfully Deleted Group 1"
        ```


# Common Error Handling

This section describes the error handling that is done in every endpoint that produces these erros. This is presented in a separate section to avoid repeating these descriptions wherever it applies.

Every error response has an `application/json` body with the content described for each error.

## 400 - Bad request

Every time the request contains a URI with and invalid QueryString or a Body with invalid Json content for that specific request, the response has a 400 status code with the following sample body:

- Body:

  ```json
  {
    "statusCode": "400",
    "message": "The request query string is invalid"
  }
  ```

## 404 - Not found

Every time the request contains a URI for a resource not managed by the API, the response has a 404 status code with the following sample body:

- Body:

  ```json
  {
    "statusCode": "404",
    "message": "Resource not found"
  }
  ```

## 500 - Internal Server Error

Every time the user tries to reach the server with a URI and the server is down for some reason, the response has a 500 status code with the following sample body:

- Body:
  ```json
  {
    "statusCode": "500",
    "message": "Server unreachable"
  }
  ```
