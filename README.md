# TrainConsistManagementApp

Java use-case exercises for train-consist operations. Main demonstrates UC20:
an empty-bogie search fails fast and prints a handled error. It is not a full
train-management system. UC1–UC20 branches are preserved.

From the repository root, with a JDK on PATH:

```sh
javac -encoding UTF-8 -d build TrainConsistMngmnt/src/TrainConsistManagement.java
java -cp build TrainConsistManagement
```

No external dependencies, database or environment variables are required.
The existing directory name is retained for compatibility.
