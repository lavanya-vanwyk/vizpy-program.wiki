When building my pipeline using Apache Parquet and Prefect, I ran into issues with Poetry trying and failing to resolve Prefect.

## Prefect you're amazing, but it's me - not you

I have a host of reasons why I chose to use [Prefect](https://github.com/lavanya-vanwyk/vizpy-program/wiki/A-Sonnet-To-Prefect,-Parquet,-and-PyArrow) for this project ovehaul.

Because Prefect is designed to handle everything from scheduling to remote infrastructure management out of the box, its standard installation brings along a dense tree of packages. Poetry's modern dependency resolver (or the legacy fallback) gets caught in an infinite loop or chokes while adding Prefect 3, it is almost always caused by a deep transitive dependency conflict. 

Not super interesting, but I wanted to share my findings after getting trapped in a dependency loop time and again,, with Poetry.

It validatated my decision to move forward to use uv.

## Using uv
In professional environments, automated tests (CI/CD pipelines) run dozens of times a day. If Poetry takes 5 to 10 minutes just to resolve and install dependencies on every single GitHub Action run, that costs a company a lot of money in cloud compute time. uv is written in Rust and completes those same installations in fractions of a second.
