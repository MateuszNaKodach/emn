---
title: Patterns
---

To model a meaningful and implementable EMN diagram, it's important to understand and apply 
**four core patterns**. Each pattern represents a common structure for how information flows 
through the system and can be visualized as a **slice** — a self-contained unit of work that 
captures everything a developer needs to implement a feature.

## State-change by command

**Trigger → Command → Event(s)**

![State change by command](../assets/img/pattern-state-change-by-command.png){ align=left, width=30% }

This pattern represents a user- or system-initiated change in state. It begins with a **Trigger**, which leads to a **Command**, 
and results in one or more **Events**.

- Use this to describe how business actions begin and what state changes they cause.
- Start with naming the boxes meaningfully, then refine them with relevant parameters.
- Example: *User clicks “Place Order” on a “Checkout screen” → “Place Order” Command → “Order Placed” Event*

## View Pattern

**Event(s) → Query → View**

![View](../assets/img/pattern-view.png){ align=left, width=50% }

This pattern defines how system state is **read**. A **View** derives its data from one or more **Events** using a **Query**.

- Use this to show what information the system makes available for display or decision-making.
- A View can only use already existing events — missing data will become obvious quickly.
- Example: *“Order Placed” + “Payment Received” Events → “Order Payment” Query → “Order Status” View*


## Automation Pattern

**Event(s) → Automated Trigger → Command → Event(s)**

![Automation](../assets/img/pattern-automation.png){ align=left, width=40% }

This pattern models **automated workflows** where the system observes data and reacts without user intervention.

- Treat the **Automated Trigger** like a robot reading a **todo list**.
- When a condition is met, it issues a **Command**, resulting in new **Events**.
- There is **no business logic** in the automation — only observation and action.
- Example: *”Order Placed” Event → “Confirmation Notification” → “Send Confirmation Email” Command → “Confirmation Sent” Event*

### Read-Model-Driven Automation

**Event(s) → Query → Automated Trigger → Command → Event(s)**

In many real-world scenarios, the automation does not react to individual events directly but instead reads
a **projection** (read model) built from one or more events. The **todo list** metaphor maps naturally to a
Query that projects relevant state from events, which the automation then reads and acts upon.

- One or more **Events** feed a **Query** (read model / projection).
- The **Automated Trigger** reads the Query result and, for each item requiring action, issues a **Command**.
- The resulting **Events** may update the same projection, removing processed items from the todo list.

#### Example: Overdue Invoice Payment Reminders

Consider a system that automatically sends payment reminders for overdue invoices:

| Element | Type | Role |
|---|---|---|
| `Invoice Created`, `Payment Received` | Events | Feed the projection |
| `Overdue Invoices` | Query | The **todo list**: projected from events, one entry per unpaid invoice past its due date |
| `Payment Reminder Scheduler` | Automation | Reads the query result; for each overdue invoice, issues a command |
| `Send Payment Reminder` | Command | Issued per overdue item on the todo list |
| `Payment Reminder Sent` | Event | Confirms the reminder was sent; updates the projection (removes the item from the todo list) |

The flow:

*”Invoice Created” + “Payment Received” Events → “Overdue Invoices” Query → “Payment Reminder Scheduler” → “Send Payment Reminder” Command → “Payment Reminder Sent” Event*

The `Overdue Invoices` query builds a projection from invoice and payment events — showing only invoices
that remain unpaid past their due date. The `Payment Reminder Scheduler` automation reads this projection
and, for each entry, issues a `Send Payment Reminder` command. The resulting `Payment Reminder Sent` event
feeds back into the projection, marking the invoice as reminded and removing it from the todo list.

## Translation Pattern

**Event(s) (source system) → Automated Trigger → Command → Event(s) (target system)**

![Translation](../assets/img/pattern-translation.png){ align=left, width=40% }


Use this when transferring knowledge or state between **different systems**.

- The structure is the same as the Automation Pattern.
- The **read side** must be limited to a single source system.
- The **write side** can publish to multiple systems using mechanisms like Pub/Sub.
- Example: *“Invoice Processed” Event from System A → Invoice Synchronizer → “Mark Invoice Processed” Command → “Invoice Processed” Event in System B*
