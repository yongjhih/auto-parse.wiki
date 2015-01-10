auto-parse is a code generator to implement setters and getters of ParseObject.

```java
@ParseClassName("GameScore")
@AutoParse // generate me to AutoParse_ParseGameScore.java
public abstract class ParseGameScore extends ParseObject implements Parcelable {

  public abstract String playerName(); // getString("playerName");
  public String playerName;            // put("playerName", name);

  public abstract Integer score();
  public Integer score;

  public abstract Boolean cheatMode();
  public Boolean cheatMode; 

  public ParseGameScore commit() { // dont be abstract method
      return this;
  }

  public static ParseGameScore create() {
    return new AutoParse_ParseGameScore();
  }
}
```

auto-parse scans all abstract methods in classes with @AutoParse:

```java
  public abstract Integer score();
  ->
  type: Integer
  name: score
```

The generation about getter:

```java
  @Override
  public $type $name() {
    return _get("$name", ($type) null);
  }
```

The generated code about getter:

```java
public class AutoParse_ParseGameScore extends ParseGameScore {
...
  @Override
  public Integer score() {
    return _get("score", (Integer) null); // selector via overloading
  }

  public int _get(String key, Integer selector) {
    return this.parseObject.getInt(key);
  }
...
```

The generated code about setter of commit():

```java
public class AutoParse_ParseGameScore extends ParseGameScore {
...
  @Override
  public ParseGameScore commit() {
    ...
    this.parseObject.put("score", this.score);
    ...
    return (ParseGameScore) this;
  }
...
```