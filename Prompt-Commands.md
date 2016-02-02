# Prompt Commands
`-gcl => Return Categories list [JSONArray]`
`-grl => Return relations list [JSONArray]`

***

`-gc <predicate> => Return a category by predicate. [JSONObject]`

***

`-gr <predicate> => Return a relation by predicate. [JSONObject]`
***
`-gci <category predicate> <instance name> => Return a category instance. [JSONObject]`
***
`-sc <keyword> => Return a list of categories. [JSONArray]`
***
`-sr <keyword> => Return a list of relations. [JSONArray]`
***
`-sci <keyword> => Return a list of category instances. [JSONArray]`
***
`-sci <category predicate> <keyword> => Return a list of instances from a especific category. [JSONArray]`
***
`-s <file url> => Save the results in a text file [JSONOBject]`

# Example of use
`java -jar zenodotus-1.1.1.jar -gci actor al_pacino -s alpacinodata.json`