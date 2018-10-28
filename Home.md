Welcome to the Bundle wiki!

mutation insert_GS {
  insert_GS(
    objects: [
      {
        isin: "",
        return_rate: "",
        date_of_issue: "",
        date_of_maturity: "",
        outstanding_stock: "",
      }
    ]
  ) {
    returning {
      isin
    }
  }
}

Curl query
```
{"query":"mutation insert_GS {\n  insert_GS(\n    objects: [\n      {\n        isin: \"askldja\",\n        return_rate: 12.0,\n        date_of_issue: \"2018-01-01\",\n        date_of_maturity: \"2018-02-01\",\n        outstanding_stock: 10000.0,\n      }\n    ]\n  ) {\n    returning {\n      isin\n    }\n  }\n}","operationName":"insert_GS"}
```


Get all Bundles query
```
query {
  Bundle{
    returns
    name
    b_allocation
    t_allocation
    maturity_period
  }
}
```
Sample query for inserting a goal

```
mutation insert_Goal {
  insert_Goal(
    objects: [
      {
        _type: "car"
        target_date: "2019-09-01"
        amount: 1990
      }
    ]
  ) {
    returning {
      _type
      target_date
      amount
    }
  }
}

```

Mutation query for custom bundle

```
mutation insert_Bundle {
  insert_Bundle(
    objects: [
      {
        b_allocation: 20
        t_allocation: 80
        maturity_period: 20
        name: "custom"
        returns: 14.0
      }
    ]
  ) {
    returning {
      name
    }
  }
}
```


