To get started with actual implementation work, we need to pick a tech stack for this project. Since there are two sides involved (Matrix and Threema), we also need to decide if we will use the same language for both sides of the bridge or if we want to have bridge made out of multiple components (which could be written in separate languages).

In terms of official SDK support, Threema offers the following according to their Gateway API documentation:
- Java
- PHP
- .net
- Python
- Rust

The Matrix side of things has a lot more options. There's probably even too many to list here. It seems that all of the languages mentioned above also have some kind of SDK for Matrix available – except PHP (seems there is no libolm suport/binding for PHP).

As for our personal preferences and experiences: We both have a degree in technical Computer Science, so we have experiences in many languages (both low- and high-level, compiled and interpreted). From the languages mentioned by Threema, we do have noteworthy experience in Java and PHP.

So, PHP would have been our preferred choice if there was libolm support. But both on the Threeema and Matrix side, the code quality and popularity of the Rust SDKs seem to be very good. Especially Matrix has recently been pushing their Rust SDK a lot. So for now, we decided to go and try to build a monolithic bridge (meaning, we will have one single executable) using Rust as our programming language.