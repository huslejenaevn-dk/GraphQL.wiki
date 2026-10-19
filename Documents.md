> [!IMPORTANT]
> All examples below are based on fictional data and not related to real decisions made by municipal boards.

# Decisions
`decisions` and `pagedDecisions` query objects, as well as the `decision` object on `addresses` and `pagedAddresses`, can contain a reference to a decision document which must be fetched separately. The decision document is in the format of Portable Document Format (PDF). Read more about query objects on the [[Queries|Queries]] page.

The field is named: `decisionDocumentId` and contains a GUID. This GUID must be used to fetch the document on the following URL:

https://gql.huslejenaevn.dk/api/decisiondocument/{decisionDocumentId}

Such as:

https://gql.huslejenaevn.dk/api/decisiondocument/e4e26f13-ca34-4c08-8169-1f17e0430742

An API key must be provided as a custom HTTP Header named `X-API-KEY` to any fetch document.

The reference is only provided when the decision document has been approved for publication. If the document does not exist, the response is `404 Not Found`, and if it is not approved for publication, the response is `403 Forbidden`.