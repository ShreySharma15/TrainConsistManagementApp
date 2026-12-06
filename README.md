![Train Consist Management original project banner](docs/assets/banner.svg)

# Train Consist Management

A branch-based Java series exploring train-consist operations and defensive programming.

![Java](docs/assets/badges/java.svg)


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


<details>
<summary>Preserved use-case branch index</summary>

| Branch | Recorded branch-tip subject |
|---|---|
| `UC1` | Use Case 1: Initialize Train and Display Consist Summary |
| `UC2` | Use Case 2: Add Passenger Bogies to Train |
| `UC3` | Use Case 3: Track Unique Bogie IDs |
| `UC4` | Use Case 4: Maintain Ordered Bogie Consist |
| `UC5` | Use Case 5: Preserve Insertion Order of Bogies |
| `UC6` | Use Case 6: Map Bogie to Capacity (HashMap) |
| `UC7` | Use Case 7: Sort Bogies by Capacity (Comparator) |
| `UC8` | Use Case 8: Filter Passenger Bogies Using Streams |
| `UC9` | Merge branch 'main' into UC9 |
| `UC10` | Use Case 10: Count Total Seats in Train |
| `UC11` | Use Case 11: Validate Train ID and Cargo Code |
| `UC12` | Use Case 12: Safety Compliance Check for Goods Bogies |
| `UC13` | Use Case 13: Performance Comparison (Loops vs Streams) |
| `UC14` | Use Case 14: Handle Invalid Bogie Capacity (Custom Exception) |
| `UC15` | Use Case 15: Safe Cargo Assignment Using try-catch-finally |
| `UC16` | Use Case 16: Sort Passenger Bogies by Capacity |
| `UC17` | Use Case 17: Sort Bogie Names Using Arrays.sort() |
| `UC18` | Use Case 18: Linear Search for Bogie ID |
| `UC19` | Use Case 19: Binary Search for Bogie ID |
| `UC20` | Use Case 20: Exception Handling During Search Operations |

*Branch subjects are an index of existing snapshots, not proof that all exercises run from main.*

</details>


## Attribution and verification

Application source, dependencies, existing assets and licensing are preserved. No new build, model training, dependency installation or provider/database test is claimed by this documentation refresh. [Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md). No project software licence was added.
