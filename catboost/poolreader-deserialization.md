# Java Deserialization of Pool Files in CatBoost for Spark

## Summary

CatBoost for Apache Spark can save a training data set (a "pool") to a folder and load it again. Two files in this folder are serialized Java objects. `PoolReader.load()` reads them without a class filter, so a prepared pool folder can create any Java object that the class path allows in the Spark driver of the person who loads it.

---

## Metadata

| Field              | Value |
|--------------------|-------|
| CVE ID             | Not assigned yet |
| Supplier           | Yandex |
| Product            | CatBoost for Apache Spark (`catboost-spark` on Maven Central, source in [catboost/catboost](https://github.com/catboost/catboost)) |
| Vulnerability Type | CWE-502: Deserialization of Untrusted Data |
| Affected Component | `PoolReader.load()` in `PoolReader.scala`, through `SerializationHelpers.readObject()` |
| Affected Versions  | Up to `1.2.10`, the newest release, and `master` on 31 December 2026 |
| Patched Version    | None as of 31 December 2026 |
| Credits            | Katriel Moses (finder) |

---

## Vulnerability Details

### Root Cause

A saved pool contains the data as normal Spark tables, a JSON file with metadata, and the files `quantizedFeaturesInfo` and `paramMap`. `PoolReader.load(path)` opens the last two with `ObjectInputStream.readObject()`. The cast to the expected type happens after the object exists. The path can be any file system that Hadoop supports, such as HDFS or S3.

A pool looks like data. Nothing in the API says that a pool folder must be trusted as much as program code.

### Affected Component

Both files are in `catboost/spark/catboost4j-spark/core/src/main/scala` (v1.2.10):

- `PoolReader.scala`, lines 82 to 91
- `SerializationHelpers.scala`, lines 9 to 29

### Vulnerable Code

```scala
// PoolReader.scala
val paramMap = SerializationHelpers.readObject[ParamMap](
  fileSystem,
  new HadoopFsPath(path, "paramMap"),
  false
)

// SerializationHelpers.scala
val objectStream = new ObjectInputStream(inputStream)
try {
  objectStream.readObject().asInstanceOf[T]
```

---

## Proof of Concept

I used the published package `catboost-spark_3.5_2.12` 1.2.10 with Apache Spark 3.5.10 and Java 17. The victim saves a pool and loads it, which works. Then the attacker, who can write to the folder, replaces the file `paramMap`. The victim loads the pool again with the same line of code:

```scala
Pool.read(spark).load("/tmp/pool")
```

The new file contains a serialized `HashMap` with a `java.net.URL` as key. It uses only classes of the Java runtime. When Java rebuilds the map, it looks up the host name of the URL, which shows that the object was read. It does no harm.

![Figure 1: After the change of paramMap, the load looks up the name read-by-pool.attacker.example before it fails on the wrong type](./assets/poolreader.png)

---

## Impact

The attacker creates objects of any serializable class on the class path of the Spark driver. If a suitable gadget chain is there, this runs code with the rights of the person or the job that loads the pool. This matters when pools are shared, for example in a common HDFS or S3 folder, or when a pool comes from another team or from the internet.

Limits:

- I proved the deserialization, not code execution. I did not look for a gadget chain in Spark 3.5.10.
- The attacker must be able to change the pool folder, or must get the victim to load a folder of the attacker.

---

## Fix

There is no fixed version as of 31 December 2026. The parameters can be stored as JSON, as Spark does for its own models, and the quantization data in the binary format that CatBoost already has. As a first step, `SerializationHelpers.readObject()` can set an `ObjectInputFilter` that allows only the expected classes.

Until then, load only pools that you saved yourself, and limit the write access to the folders where pools are stored.

---

## Timeline

| Date | Event |
|------|-------|
| 27 June 2026 | VulnCheck reported the finding to the CatBoost maintainers through GitHub Security Advisories, with a disclosure deadline of 120 days |
| 8 July, 25 July, 16 September 2026 | VulnCheck asked again, no reply |
| 19 October 2026 | The reserved IDs for the two CatBoost findings (CVE-2026-57519 and CVE-2026-57526) were rejected because no public reference existed |
| 24 October 2026 | Disclosure deadline passed without a fix |
| 31 December 2026 | Tested again: the problem is still in the newest version. Published here |

---

## References

- [Source folder with PoolReader.scala and SerializationHelpers.scala in v1.2.10](https://github.com/catboost/catboost/tree/v1.2.10/catboost/spark/catboost4j-spark/core/src/main/scala)
- [catboost/catboost](https://github.com/catboost/catboost)
