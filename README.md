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
| **IDE Support** | PyC
