# Costs: the write classes

Reads read stored data, call no provider and cost nothing. Every write has one class. `list_operations`, `notou --help --json` and each description show it.

| Class               | What it means                                                                                                      | Before you call it                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| `data`              | Changes Notou AI data only                                                                                         | Nothing more than the person's request                                                         |
| `capped`            | Uses a monthly plan cap or plan capacity (discovery, research runs, Google searches, Trends, site audit, Site SEO) | Say that it uses the monthly cap                                                               |
| `credits`           | Spends AI credits or the Content allowance                                                                         | Quote first when a quote operation exists, tell the person the cost, go on only with their yes |
| `customer_property` | Changes the customer's site or repository                                                                          | Person only: you cannot call it                                                                |
| `account`           | Keys, connections, members, workspace settings                                                                     | Only when the person asked for it                                                              |

## The credit limit of a key

A key spends AI credits only up to its own monthly credit limit. A new key's limit is 0, so its first paid call answers `credit_limit_reached`. Only a person raises it, in Settings › API keys. This is a safe default, not a fault.

## Free alternatives to check first

- Daily monitoring already answers every tracked prompt. Do not run a prompt "now" unless the person needs today's answer.
- A report reads stored data: making one spends nothing.
- A quote is free and changes nothing.
