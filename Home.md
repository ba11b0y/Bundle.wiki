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