# Clean Code JavaScript concepts
## 1
Before
```
app.post("/update", urlencodedParser, async (req, res) => {
  id = req.params.id;
  const antwoorden = {
    userID: req.body.userID,
    name: req.body.name,
    maxPrijs: req.body.maxPrijs,
  };

  console.log(antwoorden);
  const db = client.db(dbName);
  
  db.collection("people")
  db.updateOne({ userID: req.body.userID }, { $set: antwoorden }, (id) => {
    console.log(antwoorden.name + " geupdate antwoorden");
  });
  res.render(
    "pages/matchresultaten",
    { antwoorden: antwoorden },
    console.log("formulier updaten gelukt")
  );
});
```
After
```
app.post("/update", urlencodedParser, async (req, res) => {
  const id = req.params.id;
  const db = client.db(dbName);
  const antwoorden = {
    userID: req.body.userID,
    name: req.body.name,
    maxPrijs: req.body.maxPrijs,
  };

  console.log(antwoorden);

  await db
    .collection("people")
    .updateOne({ userID: req.body.userID }, { $set: antwoorden }, (id) => {
      console.log(antwoorden.name + " geupdate antwoorden");
    });
  res.render(
    "pages/matchresultaten",
    { antwoorden: antwoorden },
    console.log("formulier updaten gelukt")
  );
});
```

## 2
