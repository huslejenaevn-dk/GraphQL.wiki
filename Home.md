> [!IMPORTANT]
> The new huslejenaevn.dk, including GraphQL API, will be released in late 2024 and will only then be accessible for external parties.

# Huslejenaevn.dk and GraphQL API

Huslejenaevn.dk uses [GraphQL](https://graphql.org/) as a query language for the API exposing resources in regards to published decisions (da: _offentliggjorte afgørelser_) made by the Rent boards (da: _huslejenævn_) and Resident complaints boards (_beboerklagenævn_) in the municipalities of Denmark.

Anyone can request access to these resources as they are publicly available but it requires obtaining an API key. Please contact naevn@sbst.dk for obtaining such an API key. You will need to provide contact information and your purpose of access to these resources.

The GraphQL API are available at:

https://gql.huslejenaevn.dk

The API key must be provided as a custom HTTP Header named `X-API-KEY`.

For testing purposes you can use a GraphQL client such as:

* https://eat.bananacakepop.com/
* https://cloud.hasura.io/public/graphiql/
* https://altairgraphql.dev/

These are great tools for getting started with GraphQL API for huslejenaevn.dk.

# Getting started
For a generic introduction to querying data with GraphQL we recommend to read:

* https://graphql.org/learn/

The most simple query object in huslejenaevn.dk is the municipality query object. It returns a list of municipalities which is of type `Municipality` with two fields, `municipalityCode` and `name`.

Using an API client, such as [Postman](https://www.postman.com/) or [Insomnia](https://insomnia.rest/), the list of municipalities can be queried like this (remember to provide a valid API key as the custom HTTP header named `X-API-KEY`):

```GraphQL
query {
  municipalities{
    municipalityCode
    name
  }
}
```

It will return JSON such as:

```JSON
{
  "data": {
    "municipalities": [
      {
        "municipalityCode": "0510",
        "name": "Haderslev Kommune"
      },
      ...
      {
        "municipalityCode": "0360",
        "name": "Lolland Kommune"
      }
    ]
  }
}		
```

For filtering and sorting data, GraphQL API for huslejenaevn.dk uses Input types in order to group a set of arguments together, and then be used as an argument to another field.

As an example, if the list of municipalities should be filtered to only municipalities with letters "Ka" in the name, it can be queried like this:

```GraphQL
query {
  municipalities (where: {name: {contains: "Ka"}}) {
    municipalityCode
    name
  }
}
```

Which returns:

```JSON
{
  "data": {
    "municipalities": [
      {
        "municipalityCode": "0326",
        "name": "Kalundborg Kommune"
      },
      {
        "municipalityCode": "0746",
        "name": "Skanderborg Kommune"
      },
      {
        "municipalityCode": "0756",
        "name": "Ikast-Brande Kommune"
      }
    ]
  }
}
```

`where` and `order` arguments are usually available for all types and fields. It is also possible to use `and` and `or` with multiple arguments such as:

```GraphQL
query {
  municipalities(
    where: {
      or: { municipalityCode: { contains: "03" }, name: { contains: "La" } }
    }
  ) {
    municipalityCode
    name
  }
}
```
Which returns:

```JSON
{
  "data": {
    "municipalities": [
      {
        "municipalityCode": "0330",
        "name": "Slagelse Kommune"
      },
      {
        "municipalityCode": "0360",
        "name": "Lolland Kommune"
      }
    ]
  }
}
```

This hopefully provides an overall understanding of the GraphQL API for huslejenaevn.dk.

Read more about querying the GraphQL API for huslejenaevn.dk on the [[Best Practices|Best Practices]] and [[Queries|Queries]] pages.