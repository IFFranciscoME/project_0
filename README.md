
# High Level System

```
┌─────────┐    ┌─────────────┐    ┌─────────────┐    ┌──────┐
│ SOURCE  │───▶│ PROCESSING  │───▶│ TRANSMITTER │───▶│ SINK │
└─────────┘    └─────────────┘    └─────────────┘    └──────┘
```

All of these are an async tokio task, and they are connected via channels.

## Source

- Generates imaginary blockchain transactions. 
- There are different types of different sizes (byte lengths).
- Transactions may or may not have dependencies on previous transactions (Option<parent_signature>).
- Each transaction has a different inherent 'value'.

## Processing

This is yours to fill in, you need to read the transactions as they are generated, and pass along transactions in a way that maximizes your 'points'.

## Transmitter

The transmitter reads transactions (only up to 4096 bytes at a time!) every 10ms, and forwards them to the sink.

## Sink

The sink validates the transactions, checks any dependencies, and measures the transaction value.

## Objective and Constraints

- The goal is to get as many points as you can in 10 seconds.
- The only constraint is that you cannot edit any files in the ./src/constraints directory. 

