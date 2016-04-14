# OpenFn Documentation

1. [[Connecting Source Apps|1.-Connecting-Source-Apps]]
2. [[Filters|2.-Filters]]
3. [[Credentials|3.-Credentials]]
4. [[Jobs|4.-Jobs]]
5. [[History (Messages & Runs)|5.-History]]
6. [[Troubleshooting|6.-Troubleshooting]]
7. [[Do It Yourself Hosting and Setup|7.-DIY]]
8. [[Migrating from v1.0|8.-Migrating-From-v1.0]]

## Introduction
> So, OpenFn does what now?

1. A source application sends **messages** to your project’s **inbox** when something happens.

2. **Jobs** will be triggered, based on your **filters**, and use the data in those messages to attempt specific actions in destination systems.

3. The **logs** are recorded so you can see precisely what happened and when and where it happened to take action in the event of a failed attempt—like editing the job or even the source message and trying it again.

OpenFn has harnessed the extreme  stability and scalability of Erlang to coordinate these actions and provide users with email alerts, project management tools, and an online job writing IDE.

In this guide you'll find documentation to help you write filters and jobs, along with explanations of OpenFn's key concepts.

If you have any questions, please don't hesitate to email [admin@openfn.org](mailto:admin@openfn.org).