扩展支付系统的挑战

- 随着 Uber 的发展，对可扩展系统的需求变得显而易见。最初的单体系统在处理数十亿次乘车和支付时效率低下，导致延迟、错误和漏洞。

- 服务分散、性能不稳定等问题导致司机和客户的体验不尽人意。

引入的主要创新

- 微服务架构： 以数千个相互连接的小型应用程序取代单体应用程序，增强了灵活性和可扩展性。

- 双录会计： 确保每笔交易都是平衡的（贷方和借方），提供可靠性并防止数据丢失。

- 工作订单系统： 一种开创性的方法，使每次出车或送货都成为一项 "工作"，允许动态调整，如在中途增加停靠站点。

账簿存储和不可变交易

- 为了确保稳健的财务跟踪，Uber 开发了自己的 "账簿存储"，克服了 MySQL 或 Postgres 等传统数据库的局限性。

- 该系统的不变性确保了任何交易都不会丢失或被修改，即使在出错时也能保持完整性。

数据库迁移策略

- Uber 使用基于检查点的系统迁移了 2500 亿条记录（300TB）。这种方法最大限度地降低了风险，避免了冗余，并确保了高效迁移。

- 创新的 Shadow Rider 系统保持了新旧数据库之间的实时数据同步，防止了运营中断。

索引编制： 管理数以万亿计的记录

- Uber 创建了数以万亿计的索引来优化性能，从强一致性（用于实时操作，如信用保留）到最终一致性（时间敏感度较低的任务）。

- 基于时间的索引实现了高效的存储管理，将旧数据转移到成本效益高的冷存储中，同时保持近期数据随时可访问。

可扩展性、可靠性和创新

- 通过平衡技术与业务需求，Uber 在每天数以百万计的交易中保持了无缝运营。其工程师展示了量身定制的解决方案如何能够超越现成的技术。


The Challenge of Scaling Payment Systems

- As Uber grew, the need for a scalable system became apparent. Initial monolithic systems were inefficient with billions of rides and payments, leading to delays, errors, and vulnerabilities.

- Problems like fragmented services and unstable performance resulted in an unsatisfactory experience for drivers and customers.

Key Innovations Introduced

- Microservices Architecture: Replacing the monolith with thousands of smaller, interconnected applications enhanced flexibility and scalability.

- Double-Entry Accounting: Implemented to ensure that every transaction is balanced (credit and debit), providing reliability and preventing data loss.

- Job Order System: A groundbreaking approach where each trip or delivery became a \"job,\" allowing dynamic adjustments such as adding stops mid-trip.

Ledger Store and Immutable Transactions

- To ensure robust financial tracking, Uber developed its own \"Ledger Store,\" overcoming the limitations of traditional databases like MySQL or Postgres.

- The system's immutability ensured no transaction could be lost or modified, preserving integrity even during errors.

Database Migration Strategies

- Uber migrated 250 billion records (300TB) using a checkpoint-based system. This approach minimized risks, avoided redundancies, and ensured efficient migration.

- The innovative Shadow Rider system maintained live data synchronization between old and new databases, preventing operational disruptions.

Indexing: Managing Trillions of Records

- Uber created trillions of indexes to optimize performance, ranging from strongly consistent (for real-time operations like credit holds) to eventual consistency (less time-sensitive tasks).

- Time-Based Indexing allowed efficient storage management, moving older data to cost-effective cold storage while keeping recent data readily accessible.

Scalability, Reliability, and Innovation

- By balancing technology with business needs, Uber maintained seamless operations across millions of daily transactions. Its engineers demonstrated how tailor-made solutions can outperform off-the-shelf technologies.
![diagram_550e460d21e54d738e5b7eed47b38692](https://github.com/user-attachments/assets/835e733d-6918-4697-b987-cced1d293f6e)
