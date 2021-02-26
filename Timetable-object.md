The timetable object is an array of lines indexed by the LineID as a `String`.
Each line object contains a field `stations`, which is an array of all its stations, indexed by its position on a line as a `Number`.
Each station has a condition object, storing all its constraints.

```
timetable = [
    [line : String] = {
        stations = [ stationinfo ]
        hasTimetable = true
    },
    ...
]

stationInfo = {
    conditions = condition : Condition,
    inboundTime = 1 : Number
}

conditions = {
    type = "None"| "ArrDep" | "minWait" | "debounce" | "moreFancey"
    ArrDep = [{arrMin: Number, arrSec: Number, depMin: Number, depSec: Number, }]
    minWait = {}
    debounce  = {min: Number, sec: Number}
    moreFancey = {}
}
```