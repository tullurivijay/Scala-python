# PySpark vs Scala Spark - Complete Comparison

## Package Management & Build Tools

| Feature | PySpark (Python) | Scala Spark |
|---------|------------------|-------------|
| **Package Manager** | `pip` | `sbt` (Simple Build Tool) |
| **Dependency File** | `requirements.txt` or `pyproject.toml` | `build.sbt` |
| **Install Package** | `pip install pyspark` | `libraryDependencies += "org.apache.spark" %% "spark-core" % "3.5.0"` |
| **Virtual Environment** | `python -m venv myenv` | Not needed (JVM isolation) |
| **List Dependencies** | `pip list` or `pip freeze` | `sbt dependencyTree` |
| **Run Application** | `python app.py` or `spark-submit app.py` | `sbt run` or `spark-submit app.jar` |
| **Build/Compile** | Not needed (interpreted) | `sbt compile` or `sbt package` |
| **REPL** | `pyspark` or `python` | `spark-shell` or `scala` |

---

## Data Types Comparison

| Concept | PySpark | Scala Spark |
|---------|---------|-------------|
| **Integer** | `IntegerType()` | `IntegerType` or `Int` |
| **Long** | `LongType()` | `LongType` or `Long` |
| **Float** | `FloatType()` | `FloatType` or `Float` |
| **Double** | `DoubleType()` | `DoubleType` or `Double` |
| **String** | `StringType()` | `StringType` or `String` |
| **Boolean** | `BooleanType()` | `BooleanType` or `Boolean` |
| **Date** | `DateType()` | `DateType` |
| **Timestamp** | `TimestampType()` | `TimestampType` |
| **Array** | `ArrayType(StringType())` | `ArrayType(StringType)` |
| **Map/Dict** | `MapType(StringType(), IntegerType())` | `MapType(StringType, IntegerType)` |
| **Struct** | `StructType([StructField("name", StringType())])` | `StructType(Seq(StructField("name", StringType)))` |
| **Null** | `None` | `null` |
| **Decimal** | `DecimalType(10, 2)` | `DecimalType(10, 2)` |

---

## Data Structures Comparison

| Structure | PySpark (Python) | Scala Spark | Notes |
|-----------|------------------|-------------|-------|
| **List** | `[1, 2, 3, 4, 5]` | `List(1, 2, 3, 4, 5)` | Immutable in Scala |
| **Mutable List** | `[1, 2, 3]` (all lists mutable) | `ListBuffer(1, 2, 3)` or `Array(1, 2, 3)` | Need import in Scala |
| **Dictionary/Map** | `{"key": "value"}` | `Map("key" -> "value")` | Immutable in Scala |
| **Set** | `{1, 2, 3}` | `Set(1, 2, 3)` | Immutable in Scala |
| **Tuple** | `(1, "Alice", 25)` | `(1, "Alice", 25)` | Same syntax! |
| **Range** | `range(1, 10)` | `1 until 10` or `1 to 10` | `until` excludes end |
| **DataFrame** | `pyspark.sql.DataFrame` | `org.apache.spark.sql.DataFrame` | Same concept |
| **Dataset** | Not available (type-unsafe) | `Dataset[T]` | Type-safe, Scala only |
| **RDD** | `pyspark.RDD` | `org.apache.spark.rdd.RDD[T]` | Legacy API |

---

## Package Imports Comparison

### Core Spark Imports

| Purpose | PySpark | Scala Spark |
|---------|---------|-------------|
| **SparkSession** | `from pyspark.sql import SparkSession` | `import org.apache.spark.sql.SparkSession` |
| **DataFrame** | `from pyspark.sql import DataFrame` | `import org.apache.spark.sql.DataFrame` |
| **Row** | `from pyspark.sql import Row` | `import org.apache.spark.sql.Row` |
| **All Functions** | `from pyspark.sql.functions import *` | `import org.apache.spark.sql.functions._` |
| **Specific Functions** | `from pyspark.sql.functions import col, lit, when` | `import org.apache.spark.sql.functions.{col, lit, when}` |
| **Types** | `from pyspark.sql.types import *` | `import org.apache.spark.sql.types._` |
| **Window Functions** | `from pyspark.sql.window import Window` | `import org.apache.spark.sql.expressions.Window` |

### Streaming Imports

| Purpose | PySpark | Scala Spark |
|---------|---------|-------------|
| **Streaming Query** | `from pyspark.sql.streaming import StreamingQuery` | `import org.apache.spark.sql.streaming.StreamingQuery` |
| **Trigger** | `from pyspark.sql.streaming import Trigger` | `import org.apache.spark.sql.streaming.Trigger` |

### RDD Imports (Legacy)

| Purpose | PySpark | Scala Spark |
|---------|---------|-------------|
| **RDD** | `from pyspark import RDD` | `import org.apache.spark.rdd.RDD` |
| **SparkContext** | `from pyspark import SparkContext` | `import org.apache.spark.SparkContext` |

### Utility Imports

| Purpose | PySpark | Scala Spark |
|---------|---------|-------------|
| **Broadcast** | `from pyspark import SparkContext` → `sc.broadcast()` | `import org.apache.spark.broadcast.Broadcast` |
| **Accumulator** | `sc.accumulator()` | `import org.apache.spark.util.AccumulatorV2` |

---

## Folder Structure Comparison

### PySpark Project Structure

```
my-pyspark-project/
├── requirements.txt          # Dependencies
├── setup.py                  # Package setup (optional)
├── pyproject.toml           # Modern Python config (optional)
├── README.md
├── .gitignore
├── src/                     # Source code
│   ├── __init__.py
│   ├── main.py             # Entry point
│   ├── jobs/
│   │   ├── __init__.py
│   │   ├── etl_job.py
│   │   └── aggregation_job.py
│   ├── transformations/
│   │   ├── __init__.py
│   │   └── data_cleaner.py
│   └── utils/
│       ├── __init__.py
│       └── spark_utils.py
├── tests/
│   ├── __init__.py
│   ├── test_etl_job.py
│   └── test_transformations.py
├── config/
│   ├── dev.yaml
│   ├── prod.yaml
│   └── application.conf
└── data/
    ├── input/
    └── output/
```

### Scala Spark Project Structure

```
my-scala-project/
├── build.sbt                # Build configuration
├── project/
│   ├── build.properties     # SBT version
│   └── plugins.sbt          # SBT plugins
├── README.md
├── .gitignore
├── src/
│   ├── main/
│   │   ├── scala/
│   │   │   └── com/
│   │   │       └── company/
│   │   │           └── project/
│   │   │               ├── Main.scala           # Entry point
│   │   │               ├── jobs/
│   │   │               │   ├── ETLJob.scala
│   │   │               │   └── AggregationJob.scala
│   │   │               ├── transformations/
│   │   │               │   └── DataCleaner.scala
│   │   │               └── utils/
│   │   │                   └── SparkUtils.scala
│   │   └── resources/
│   │       ├── application.conf
│   │       └── log4j.properties
│   └── test/
│       └── scala/
│           └── com/
│               └── company/
│                   └── project/
│                       ├── ETLJobTest.scala
│                       └── DataCleanerTest.scala
├── target/                  # Compiled output (ignored in git)
└── data/
    ├── input/
    └── output/
```

---

## Syntax Comparison

### Variables & Constants

| Feature | PySpark | Scala Spark |
|---------|---------|-------------|
| **Immutable** | No built-in keyword (convention: UPPERCASE) | `val x = 10` |
| **Mutable** | `x = 10` (default) | `var x = 10` |
| **Type Annotation** | `x: int = 10` (optional) | `val x: Int = 10` (optional) |

### Functions

| Feature | PySpark | Scala Spark |
|---------|---------|-------------|
| **Define Function** | `def add(a, b): return a + b` | `def add(a: Int, b: Int): Int = a + b` |
| **Lambda** | `lambda x: x * 2` | `(x: Int) => x * 2` or `_ * 2` |
| **Default Args** | `def greet(name, msg="Hello")` | `def greet(name: String, msg: String = "Hello")` |
| **Variable Args** | `def sum(*args)` | `def sum(args: Int*)` |

### Classes & Objects

| Feature | PySpark | Scala Spark |
|---------|---------|-------------|
| **Class** | `class Person:` | `class Person` |
| **Data Class** | `@dataclass class Person:` | `case class Person(...)` |
| **Constructor** | `def __init__(self, name):` | Automatic in case class |
| **Singleton** | Module-level code | `object MyObject` |
| **Static Method** | `@staticmethod` | Put in `object` (companion) |

### Control Flow

| Feature | PySpark | Scala Spark |
|---------|---------|-------------|
| **If-Else** | `if x > 10: ... else: ...` | `if (x > 10) ... else ...` |
| **For Loop** | `for i in range(10):` | `for (i <- 0 until 10)` |
| **While Loop** | `while x < 10:` | `while (x < 10)` |
| **List Comprehension** | `[x*2 for x in list]` | `list.map(_ * 2)` or `for (x <- list) yield x*2` |
| **Pattern Matching** | Match statement (Python 3.10+) | `x match { case ... }` |

---

## DataFrame Operations Comparison

### Creating DataFrames

| Operation | PySpark | Scala Spark |
|-----------|---------|-------------|
| **From List** | `spark.createDataFrame([(1, "A")], ["id", "name"])` | `Seq((1, "A")).toDF("id", "name")` |
| **From Dict** | `spark.createDataFrame([{"id": 1, "name": "A"}])` | `Seq(Map("id" -> 1, "name" -> "A")).toDF()` |
| **From Case Class** | N/A (no type safety) | `Seq(Person(1, "A")).toDF()` |
| **Read CSV** | `spark.read.csv("file.csv", header=True)` | `spark.read.option("header", "true").csv("file.csv")` |
| **Read Parquet** | `spark.read.parquet("file.parquet")` | `spark.read.parquet("file.parquet")` |

### Selecting Columns

| Operation | PySpark | Scala Spark |
|-----------|---------|-------------|
| **Select** | `df.select("name", "age")` | `df.select("name", "age")` or `df.select($"name", $"age")` |
| **Select with col** | `df.select(col("name"), col("age"))` | `df.select($"name", $"age")` |
| **Select All** | `df.select("*")` | `df.select("*")` or `df.select($"*")` |

### Filtering

| Operation | PySpark | Scala Spark |
|-----------|---------|-------------|
| **Filter** | `df.filter(col("age") > 18)` | `df.filter($"age" > 18)` or `df.filter(col("age") > 18)` |
| **Where** | `df.where(col("age") > 18)` | `df.where($"age" > 18)` |
| **Multiple Conditions** | `df.filter((col("age") > 18) & (col("city") == "NYC"))` | `df.filter($"age" > 18 && $"city" === "NYC")` |

### Adding/Modifying Columns

| Operation | PySpark | Scala Spark |
|-----------|---------|-------------|
| **Add Column** | `df.withColumn("new_col", col("age") + 1)` | `df.withColumn("new_col", $"age" + 1)` |
| **Rename Column** | `df.withColumnRenamed("old", "new")` | `df.withColumnRenamed("old", "new")` |
| **Drop Column** | `df.drop("column_name")` | `df.drop("column_name")` or `df.drop($"column_name")` |
| **Conditional** | `df.withColumn("cat", when(col("age") < 18, "minor").otherwise("adult"))` | `df.withColumn("cat", when($"age" < 18, "minor").otherwise("adult"))` |

### Aggregations

| Operation | PySpark | Scala Spark |
|-----------|---------|-------------|
| **Count** | `df.count()` | `df.count()` |
| **GroupBy + Agg** | `df.groupBy("city").agg(avg("age"), count("*"))` | `df.groupBy("city").agg(avg("age"), count("*"))` or `df.groupBy($"city").agg(avg($"age"), count("*"))` |
| **Sum** | `df.agg(sum("salary"))` | `df.agg(sum("salary"))` or `df.agg(sum($"salary"))` |

### Joins

| Operation | PySpark | Scala Spark |
|-----------|---------|-------------|
| **Inner Join** | `df1.join(df2, "id", "inner")` | `df1.join(df2, "id")` or `df1.join(df2, Seq("id"), "inner")` |
| **Left Join** | `df1.join(df2, "id", "left")` | `df1.join(df2, Seq("id"), "left")` |
| **Join Condition** | `df1.join(df2, df1.id == df2.id)` | `df1.join(df2, df1("id") === df2("id"))` |

---

## String Interpolation & Formatting

| Feature | PySpark | Scala Spark |
|---------|---------|-------------|
| **String Template** | `f"Hello, {name}!"` | `s"Hello, $name!"` |
| **Expression** | `f"Age: {age + 1}"` | `s"Age: ${age + 1}"` |
| **Formatting** | `f"Pi: {pi:.2f}"` | `f"Pi: $pi%.2f"` |
| **Raw String** | `r"C:\path\to\file"` | `raw"C:\path\to\file"` |

---

## UDFs (User Defined Functions)

| Feature | PySpark | Scala Spark |
|---------|---------|-------------|
| **Define UDF** | `@udf(IntegerType())` <br> `def add_one(x): return x + 1` | `val addOne = udf((x: Int) => x + 1)` |
| **Register UDF** | `spark.udf.register("add_one", add_one)` | `spark.udf.register("addOne", addOne)` |
| **Use in SQL** | `spark.sql("SELECT add_one(age) FROM table")` | `spark.sql("SELECT addOne(age) FROM table")` |
| **Use in DF** | `df.withColumn("age_plus", add_one(col("age")))` | `df.withColumn("age_plus", addOne($"age"))` |

---

## Spark Session Creation

| Feature | PySpark | Scala Spark |
|---------|---------|-------------|
| **Create Session** | `spark = SparkSession.builder \`<br>`.appName("MyApp") \`<br>`.getOrCreate()` | `val spark = SparkSession.builder()`<br>`.appName("MyApp")`<br>`.getOrCreate()` |
| **Set Config** | `.config("spark.sql.shuffle.partitions", "200")` | `.config("spark.sql.shuffle.partitions", "200")` |
| **Master** | `.master("local[*]")` | `.master("local[*]")` |
| **Import Implicits** | Not needed | `import spark.implicits._` (for `$` syntax) |
| **Stop Session** | `spark.stop()` | `spark.stop()` |

---

## Reading & Writing Data

### Read Operations

| Format | PySpark | Scala Spark |
|--------|---------|-------------|
| **CSV** | `spark.read.option("header", "true").csv("path")` | `spark.read.option("header", "true").csv("path")` |
| **Parquet** | `spark.read.parquet("path")` | `spark.read.parquet("path")` |
| **JSON** | `spark.read.json("path")` | `spark.read.json("path")` |
| **Kafka Stream** | `spark.readStream.format("kafka").option("kafka.bootstrap.servers", "...").load()` | `spark.readStream.format("kafka").option("kafka.bootstrap.servers", "...").load()` |
| **S3** | `spark.read.parquet("s3a://bucket/path")` | `spark.read.parquet("s3a://bucket/path")` |

### Write Operations

| Format | PySpark | Scala Spark |
|--------|---------|-------------|
| **Parquet** | `df.write.mode("overwrite").parquet("path")` | `df.write.mode("overwrite").parquet("path")` |
| **CSV** | `df.write.option("header", "true").csv("path")` | `df.write.option("header", "true").csv("path")` |
| **JSON** | `df.write.json("path")` | `df.write.json("path")` |
| **Partition By** | `df.write.partitionBy("year", "month").parquet("path")` | `df.write.partitionBy("year", "month").parquet("path")` |
| **Stream Write** | `df.writeStream.format("parquet").start("path")` | `df.writeStream.format("parquet").start("path")` |

---

## Performance & Features

| Feature | PySpark | Scala Spark |
|---------|---------|-------------|
| **Performance** | Slower (Python overhead) | Faster (native JVM) |
| **Type Safety** | No (runtime only) | Yes (compile-time) |
| **Datasets** | Not available | Available (type-safe) |
| **Learning Curve** | Easier (if you know Python) | Steeper (need to learn Scala) |
| **Best For** | Data exploration, prototyping, ML | Production systems, performance-critical |
| **ML Libraries** | PySpark MLlib + scikit-learn | Spark MLlib (native) |
| **Debugging** | Python debuggers (pdb) | IntelliJ IDEA, Eclipse |
| **IDE Support** | PyCharm, VS Code, Jupyter | IntelliJ IDEA (best), VS Code |

---

## Common Functions

| Function | PySpark | Scala Spark |
|----------|---------|-------------|
| **Column Reference** | `col("name")` | `$"name"` or `col("name")` or `df("name")` |
| **Literal** | `lit(10)` | `lit(10)` |
| **When/Otherwise** | `when(col("age") > 18, "adult").otherwise("minor")` | `when($"age" > 18, "adult").otherwise("minor")` |
| **Cast** | `col("age").cast("string")` | `$"age".cast("string")` or `$"age".cast(StringType)` |
| **Alias** | `col("age").alias("person_age")` | `$"age".alias("person_age")` or `$"age".as("person_age")` |
| **IsNull** | `col("age").isNull()` | `$"age".isNull` |
| **IsNotNull** | `col("age").isNotNull()` | `$"age".isNotNull` |
| **Upper** | `upper(col("name"))` | `upper($"name")` |
| **Lower** | `lower(col("name"))` | `lower($"name")` |
| **Trim** | `trim(col("name"))` | `trim($"name")` |
| **Concat** | `concat(col("first"), lit(" "), col("last"))` | `concat($"first", lit(" "), $"last")` |
| **Substring** | `substring(col("name"), 1, 3)` | `substring($"name", 1, 3)` |

---

## Window Functions

| Operation | PySpark | Scala Spark |
|-----------|---------|-------------|
| **Import** | `from pyspark.sql.window import Window` | `import org.apache.spark.sql.expressions.Window` |
| **Define Window** | `window = Window.partitionBy("city").orderBy("age")` | `val window = Window.partitionBy("city").orderBy("age")` |
| **Row Number** | `df.withColumn("row_num", row_number().over(window))` | `df.withColumn("row_num", row_number().over(window))` |
| **Rank** | `df.withColumn("rank", rank().over(window))` | `df.withColumn("rank", rank().over(window))` |
| **Lead/Lag** | `lag(col("age"), 1).over(window)` | `lag($"age", 1).over(window)` |

---

## Error Handling

| Feature | PySpark | Scala Spark |
|---------|---------|-------------|
| **Try-Except** | `try:` <br> `    ...` <br> `except Exception as e:` <br> `    print(e)` | `try {`<br>`    ...`<br>`} catch {`<br>`    case e: Exception => println(e)`<br>`}` |
| **Finally** | `finally:` <br> `    spark.stop()` | `finally {`<br>`    spark.stop()`<br>`}` |

---

## Quick Reference: Key Differences

| Aspect | PySpark | Scala Spark |
|--------|---------|-------------|
| **Null Check** | `df.filter(col("age").isNotNull())` | `df.filter($"age".isNotNull)` (no parentheses!) |
| **Equality** | `col("age") == 18` | `$"age" === 18` (use `===` for comparison) |
| **Inequality** | `col("age") != 18` | `$"age" =!= 18` or `$"age" !== 18` |
| **AND** | `(col("age") > 18) & (col("city") == "NYC")` | `$"age" > 18 && $"city" === "NYC"` |
| **OR** | `(col("age") < 18) | (col("age") > 65)` | `$"age" < 18 || $"age" > 65` |
| **Underscore** | Not used | `_` means "current element" (e.g., `_.age`) |
| **Case Sensitivity** | snake_case (Python convention) | camelCase (Scala convention) |

---

## Build Files

### requirements.txt (PySpark)
```
pyspark==3.5.0
py4j==0.10.9.7
pandas==2.0.0
numpy==1.24.0
```

### build.sbt (Scala)
```scala
name := "my-spark-app"
version := "1.0.0"
scalaVersion := "2.13.12"

libraryDependencies ++= Seq(
  "org.apache.spark" %% "spark-core" % "3.5.0",
  "org.apache.spark" %% "spark-sql" % "3.5.0"
)
```

---

---

## Code Style Guidelines & Enforcement

### PEP 8 (Python) vs Scala Style Guide

| Aspect | PEP 8 (Python) | Scala Style Guide |
|--------|----------------|-------------------|
| **Official Guide** | [PEP 8](https://peps.python.org/pep-0008/) | [Scala Style Guide](https://docs.scala-lang.org/style/) |
| **Naming Convention** | `snake_case` | `camelCase` |
| **Class Names** | `PascalCase` | `PascalCase` |
| **Constants** | `UPPER_SNAKE_CASE` | `PascalCase` or `camelCase` |
| **Private Variables** | `_variable` (single underscore) | `private val variable` |
| **Line Length** | 79 characters (code), 72 (docstrings) | 100 characters (commonly 120) |
| **Indentation** | 4 spaces | 2 spaces |
| **Blank Lines** | 2 between top-level, 1 between methods | 1 between methods |
| **Imports Order** | Standard lib → Third party → Local | Organized by package, alphabetically |
| **String Quotes** | Single `'` or double `"` (be consistent) | Double quotes `"` (standard) |
| **Trailing Commas** | Recommended in multi-line | Recommended |

### Detailed Style Comparison

#### Naming Conventions

| Type | Python (PEP 8) | Scala | Example Python | Example Scala |
|------|----------------|-------|----------------|---------------|
| **Variables** | snake_case | camelCase | `user_name` | `userName` |
| **Functions** | snake_case | camelCase | `calculate_total()` | `calculateTotal()` |
| **Classes** | PascalCase | PascalCase | `UserAccount` | `UserAccount` |
| **Constants** | UPPER_SNAKE_CASE | PascalCase/camelCase | `MAX_SIZE = 100` | `val MaxSize = 100` |
| **Private** | `_private_var` | `private val privateVar` | `_internal_method()` | `private def internalMethod()` |
| **Packages** | lowercase | lowercase.dot.notation | `mypackage` | `com.company.project` |
| **Files** | snake_case.py | PascalCase.scala | `data_processor.py` | `DataProcessor.scala` |

#### Code Layout Examples

**Python (PEP 8)**
```python
# Imports organized in groups
import os
import sys

from pyspark.sql import SparkSession
from pyspark.sql.functions import col, lit

from myproject.utils import helper_function


class DataProcessor:
    """Process data according to business rules.
    
    This class handles ETL operations.
    """
    
    MAX_RETRIES = 3  # Constant
    
    def __init__(self, spark_session):
        """Initialize the processor.
        
        Args:
            spark_session: Active Spark session
        """
        self.spark = spark_session
        self._retry_count = 0
    
    def process_data(self, input_path, output_path):
        """Process data from input to output.
        
        Args:
            input_path: Path to input data
            output_path: Path to write results
            
        Returns:
            Number of records processed
        """
        df = self.spark.read.parquet(input_path)
        
        # Transform data
        result = (df
                 .filter(col("age") > 18)
                 .select("name", "age"))
        
        result.write.parquet(output_path)
        return result.count()
```

**Scala Style**
```scala
// Imports organized by package
import org.apache.spark.sql.{SparkSession, DataFrame}
import org.apache.spark.sql.functions._

import com.company.project.utils.HelperFunctions


/**
  * Process data according to business rules.
  *
  * This class handles ETL operations.
  */
class DataProcessor(sparkSession: SparkSession) {
  
  private val MaxRetries = 3  // Constant
  private var retryCount = 0
  
  /**
    * Process data from input to output.
    *
    * @param inputPath Path to input data
    * @param outputPath Path to write results
    * @return Number of records processed
    */
  def processData(inputPath: String, outputPath: String): Long = {
    val df = sparkSession.read.parquet(inputPath)
    
    // Transform data
    val result = df
      .filter($"age" > 18)
      .select("name", "age")
    
    result.write.parquet(outputPath)
    result.count()
  }
}
```

---

## Code Quality Tools

### Linters & Formatters

| Tool Type | Python | Scala | Purpose |
|-----------|--------|-------|---------|
| **Formatter** | `black` | `scalafmt` | Auto-format code |
| **Linter** | `pylint` | `scalastyle` | Check style violations |
| **Linter (fast)** | `flake8` | `scalafix` | Fast style checking |
| **Type Checker** | `mypy` | Built-in compiler | Static type checking |
| **Import Sorter** | `isort` | Built into scalafmt | Organize imports |
| **Security** | `bandit` | `scalastyle` (limited) | Security issues |
| **Complexity** | `mccabe` (via flake8) | `scalastyle` | Code complexity |
| **Doc Checker** | `pydocstyle` | `scaladoc` | Documentation style |

### Tool Installation & Usage

#### Python Tools

| Tool | Installation | Configuration File | Usage |
|------|--------------|-------------------|-------|
| **black** | `pip install black` | `pyproject.toml` | `black .` |
| **flake8** | `pip install flake8` | `.flake8` or `setup.cfg` | `flake8 .` |
| **pylint** | `pip install pylint` | `.pylintrc` | `pylint mypackage/` |
| **mypy** | `pip install mypy` | `mypy.ini` | `mypy .` |
| **isort** | `pip install isort` | `.isort.cfg` | `isort .` |
| **bandit** | `pip install bandit` | `.bandit` | `bandit -r .` |

#### Scala Tools

| Tool | Installation | Configuration File | Usage |
|------|--------------|-------------------|-------|
| **scalafmt** | `sbt` plugin | `.scalafmt.conf` | `sbt scalafmt` |
| **scalastyle** | `sbt` plugin | `scalastyle-config.xml` | `sbt scalastyle` |
| **scalafix** | `sbt` plugin | `.scalafix.conf` | `sbt scalafix` |
| **wartremover** | `sbt` plugin | `build.sbt` | Compile-time checking |

### Configuration Examples

#### Python: pyproject.toml
```toml
[tool.black]
line-length = 88
target-version = ['py310', 'py311']
include = '\.pyi?
extend-exclude = '''
/(
  # directories
  \.git
  | \.venv
  | build
  | dist
)/
'''

[tool.isort]
profile = "black"
line_length = 88
multi_line_output = 3

[tool.mypy]
python_version = "3.10"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true

[tool.pylint.messages_control]
max-line-length = 88
disable = ["C0111", "C0103"]
```

#### Python: .flake8
```ini
[flake8]
max-line-length = 88
extend-ignore = E203, E266, E501, W503
exclude = 
    .git,
    __pycache__,
    .venv,
    build,
    dist
max-complexity = 10
```

#### Scala: .scalafmt.conf
```conf
version = "3.7.3"
runner.dialect = scala213

maxColumn = 100
indent.main = 2
indent.defnSite = 2

align.preset = more
align.tokens = [
  {code = "=>", owner = "Case"}
  {code = "=", owner = "(Enumerator.Val|Defn.(Va(l|r)|Def|Type))"}
  {code = "<-", owner = "Enumerator.Generator"}
]

rewrite.rules = [
  RedundantBraces,
  RedundantParens,
  SortModifiers,
  PreferCurlyFors
]

newlines.beforeCurlyLambdaParams = multilineWithCaseOnly
```

#### Scala: scalastyle-config.xml
```xml
<scalastyle>
  <name>Scalastyle configuration</name>
  <check level="warning" class="org.scalastyle.file.FileTabChecker" enabled="true"/>
  <check level="warning" class="org.scalastyle.file.FileLengthChecker" enabled="true">
    <parameters>
      <parameter name="maxFileLength">800</parameter>
    </parameters>
  </check>
  <check level="warning" class="org.scalastyle.scalariform.SpacesAfterPlusChecker" enabled="true"/>
  <check level="warning" class="org.scalastyle.file.WhitespaceEndOfLineChecker" enabled="true"/>
  <check level="warning" class="org.scalastyle.scalariform.ClassNamesChecker" enabled="true">
    <parameters>
      <parameter name="regex">^[A-Z][A-Za-z]*$</parameter>
    </parameters>
  </check>
  <check level="warning" class="org.scalastyle.scalariform.ObjectNamesChecker" enabled="true">
    <parameters>
      <parameter name="regex">^[A-Z][A-Za-z]*$</parameter>
    </parameters>
  </check>
</scalastyle>
```

### SBT Plugin Setup (build.sbt)

```scala
// Scalafmt
addSbtPlugin("org.scalameta" % "sbt-scalafmt" % "2.5.0")

// Scalastyle
addSbtPlugin("org.scalastyle" %% "scalastyle-sbt-plugin" % "1.0.0")

// Scalafix
addSbtPlugin("ch.epfl.scala" % "sbt-scalafix" % "0.11.0")

// Wartremover
addSbtPlugin("org.wartremover" % "sbt-wartremover" % "3.1.3")
```

---

## Pre-commit Hooks

### Python (using pre-commit)

**.pre-commit-config.yaml**
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.3.0
    hooks:
      - id: black
        language_version: python3.10

  - repo: https://github.com/pycqa/flake8
    rev: 6.0.0
    hooks:
      - id: flake8
        args: ['--max-line-length=88']

  - repo: https://github.com/pycqa/isort
    rev: 5.12.0
    hooks:
      - id: isort
        args: ['--profile=black']

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.3.0
    hooks:
      - id: mypy
        additional_dependencies: [types-all]
```

**Installation:**
```bash
pip install pre-commit
pre-commit install
```

### Scala (using sbt)

**project/plugins.sbt**
```scala
addSbtPlugin("org.scalameta" % "sbt-scalafmt" % "2.5.0")
addSbtPlugin("org.scalastyle" %% "scalastyle-sbt-plugin" % "1.0.0")
```

**Run before commit:**
```bash
sbt scalafmt
sbt scalastyle
git add .
git commit -m "message"
```

---

## IDE Integration

### Python IDEs

| IDE | Formatter | Linter | Type Checker |
|-----|-----------|--------|--------------|
| **PyCharm** | Black (plugin) | Built-in + flake8 | mypy (plugin) |
| **VS Code** | Black (extension) | flake8/pylint (extension) | mypy (extension) |
| **Jupyter** | black (via cell magic) | Limited | Limited |

**VS Code settings.json:**
```json
{
  "python.formatting.provider": "black",
  "python.linting.enabled": true,
  "python.linting.flake8Enabled": true,
  "python.linting.pylintEnabled": true,
  "python.linting.mypyEnabled": true,
  "editor.formatOnSave": true,
  "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.codeActionsOnSave": {
      "source.organizeImports": true
    }
  }
}
```

### Scala IDEs

| IDE | Formatter | Linter | Type Checker |
|-----|-----------|--------|--------------|
| **IntelliJ IDEA** | scalafmt (built-in) | Built-in inspections | Compiler (built-in) |
| **VS Code** | Metals + scalafmt | Metals | Compiler |
| **Eclipse** | Scala IDE | Limited | Compiler |

**IntelliJ IDEA:**
- Settings → Editor → Code Style → Scala → Set from... → scalafmt
- Enable "Reformat code" on save

---

## Command Cheat Sheet

### Python Code Quality Commands

```bash
# Format code with black
black .
black --check .  # Check without modifying

# Check style with flake8
flake8 .
flake8 --statistics .

# Lint with pylint
pylint mypackage/
pylint --rcfile=.pylintrc mypackage/

# Type check with mypy
mypy .
mypy --strict .

# Sort imports
isort .
isort --check-only .

# Security check
bandit -r .

# Run all checks
black . && isort . && flake8 . && mypy . && pylint mypackage/
```

### Scala Code Quality Commands

```bash
# Format code with scalafmt
sbt scalafmt
sbt scalafmtCheck  # Check without modifying

# Check style
sbt scalastyle

# Fix style issues
sbt scalafix

# Compile (includes type checking)
sbt compile

# Run all checks
sbt clean scalafmt scalastyle compile test

# Format specific file
scalafmt path/to/File.scala
```

---

## CI/CD Integration

### Python (GitHub Actions)

**.github/workflows/python-checks.yml**
```yaml
name: Python Code Quality

on: [push, pull_request]

jobs:
  quality-checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      
      - name: Install dependencies
        run: |
          pip install black flake8 pylint mypy isort bandit
          pip install -r requirements.txt
      
      - name: Check formatting with black
        run: black --check .
      
      - name: Lint with flake8
        run: flake8 .
      
      - name: Lint with pylint
        run: pylint src/
      
      - name: Type check with mypy
        run: mypy .
      
      - name: Check imports with isort
        run: isort --check-only .
      
      - name: Security check with bandit
        run: bandit -r src/
```

### Scala (GitHub Actions)

**.github/workflows/scala-checks.yml**
```yaml
name: Scala Code Quality

on: [push, pull_request]

jobs:
  quality-checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up JDK
        uses: actions/setup-java@v3
        with:
          java-version: '11'
          distribution: 'temurin'
      
      - name: Check formatting
        run: sbt scalafmtCheckAll
      
      - name: Check style
        run: sbt scalastyle
      
      - name: Compile
        run: sbt compile
      
      - name: Run tests
        run: sbt test
```

---

## Quick Reference: Style Rules

### Python (PEP 8) Key Rules

| Rule | Example | ✅ Good | ❌ Bad |
|------|---------|--------|--------|
| **Indentation** | Use 4 spaces | `def foo():` <br> `    return True` | `def foo():` <br> `  return True` |
| **Naming** | Functions/vars snake_case | `user_name = "Alice"` | `userName = "Alice"` |
| **Line Length** | Max 79 chars | Wrap long lines | Single 120-char line |
| **Imports** | One per line | `import os` <br> `import sys` | `import os, sys` |
| **Blank Lines** | 2 before top-level | 2 blank lines before class | 0 or 1 blank lines |
| **Whitespace** | Around operators | `x = y + 1` | `x=y+1` |
| **Comments** | Use sparingly | `# Calculate total` (if needed) | Obvious comments |
| **Docstrings** | Triple quotes | `"""This is a docstring."""` | `"This is a string"
