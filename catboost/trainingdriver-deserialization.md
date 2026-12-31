# Unauthenticated Java Deserialization in the CatBoost Training Driver

## Summary

CatBoost for Apache Spark trains models on a Spark cluster. During the training, the Spark driver opens a TCP port where the workers report their address. The driver reads a serialized Java object from every connection before it knows who is connected. Anyone who can reach the port can make the driver deserialize an object of their choice.

---

## Metadata

| Field              | Value |
|--------------------|-------|
| CVE ID             | Not assigned yet |
| Supplier           | Yandex |
| Product            | CatBoost for Apache Spark (`catboost-spark` on Maven Central, source in [catboost/catboost](https://github.com/catboost/catboost)) |
| Vulnerability Type | CWE-502: Deserialization of Untrusted Data |
| Affected Component | `UpdatableWorkersInfo.acceptAndProcessWorkerInfo()` in `TrainingDriver.scala` |
| Affected Versions  | Up to `1.2.10`, the newest release, and `master` on 31 December 2026. The same code is in `1.0.0` and `0.25` |
| Patched Version    | None as of 31 December 2026 |
| Credits            | Katriel Moses (finder) |

---

## Vulnerability Details

### Root Cause

`TrainingDriver` opens `new ServerSocket(listeningPort)`, which listens on all interfaces. For each connection it creates an `ObjectInputStream` and calls `readUnshared()`. The cast to `WorkerInfo` comes after that, when the object and everything inside it already exist. There is no authentication, no shared secret and no filter for the allowed classes.

With Java deserialization, the sender decides which classes are created. If the class path contains suitable classes (a "gadget chain"), this leads to code execution. Spark clusters often have many extra libraries on the class path.

The Spark settings for authentication and encryption do not cover this port, because CatBoost opens it itself.

### Affected Component

`TrainingDriver.scala` in `catboost/spark/catboost4j-spark/core/src/main/scala`, lines 88 and 91 to 108 (v1.2.10). `CatBoostPredictor.fit()` starts the driver for every training.

### Vulnerable Code

```scala
serverSocket = new ServerSocket(listeningPort)

private def acceptAndProcessWorkerInfo(callback : WorkerInfo => Unit) = {
  val socket = serverSocket.accept
  try {
    val inputStream = socket.getInputStream
    try {
      val objectInputStream = new ObjectInputStream(inputStream)
      try {
        callback(objectInputStream.readUnshared().asInstanceOf[WorkerInfo])
```

---

## Proof of Concept

I used the published package `catboost-spark_3.5_2.12` 1.2.10 with Apache Spark 3.5.10 and Java 17. The victim trains a small classifier with `CatBoostClassifier.fit()` in local mode with two partitions. For the test I set `trainingDriverListeningPort` to 21555, so the attacker does not have to search for the port. The attacker is a second container in the same network.

The object is a `HashMap` with a `java.net.URL` as key. It uses only classes of the Java runtime. When Java rebuilds the map, it looks up the host name of the URL. This shows from outside that the object was read, and it does no harm. The attacker sends the bytes and nothing else:

```python
s = socket.create_connection((driver, 21555))
s.sendall(open('payload-driver.bin', 'rb').read())
```

![Figure 1: The normal training succeeds. With the attacker, the driver looks up the name read-by-driver.attacker.example and the training fails](./assets/trainingdriver.png)

The driver (172.19.0.3) asked the attacker's DNS server for the name in the object. The error about the wrong type came after that, when the object already existed.

---

## Impact

One connection without a login stops the training. The driver also creates objects of any serializable class on its class path, with the data of the attacker. If a suitable gadget chain is on the class path, this runs code in the Spark driver, which has access to the training data and the credentials of the job.

Limits:

- I proved the deserialization and the failed training, not code execution. I did not look for a gadget chain in Spark 3.5.10.
- The attacker must reach the driver port in the network. The port is open only during a training.
- By default, the port number is chosen at random for each training, so the attacker must find it with a port scan.

---

## Fix

There is no fixed version as of 31 December 2026. A small change limits the damage: the driver should accept only the class that it expects.

```scala
objectInputStream.setObjectInputFilter(
  ObjectInputFilter.Config.createFilter(classOf[WorkerInfo].getName + ";!*"))
```

Better is a simple text format for the four values of `WorkerInfo`, together with a random secret that the driver gives to its workers through Spark.

Until then, set `trainingDriverListeningPort` to a fixed port and let only the Spark executors reach it. The JVM option `-Djdk.serialFilter` can block known dangerous packages for the whole process.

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

- [Source folder with TrainingDriver.scala and CatBoostPredictor.scala in v1.2.10](https://github.com/catboost/catboost/tree/v1.2.10/catboost/spark/catboost4j-spark/core/src/main/scala)
- [catboost/catboost](https://github.com/catboost/catboost)
