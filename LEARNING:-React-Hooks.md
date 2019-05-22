```
const [score, setScore] = useState("");
...
value={score}
onChange- {e => setScore(e.target.value)}
```


Allows you to set up the score as a string and apply a method called setScore on it without having to set up a score class

