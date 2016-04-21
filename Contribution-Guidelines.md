# Contribution Guidelines

IronVein is an open-source, community-driven project. We welcome contributions from anyone, provided you follow a few rules when doing so.

Contributions should be...
+ relevant to the project and should attempt to fit within the overall goal of the game.
+ written using good-quality, safe code that emphasised readability and common-sense (no quick hacks!).
+ written using existing project utilities where possible. There is no need to duplicate code.
+ designed to fit well with the existing codebase structure, and versatile enough to cope with future alterations to the codebase.
+ written in a style that is consistent with the project's code formatting guidelines (See [[Code Formatting Guidelines]]).

Some things to note:
+ Complexity is only a good thing when it comes to the final user experience. Code should be written in a simple, obvious and well-documented (comments where necessary) manner such that others can easily understand how it works with little more than a glance.
+ Inevitably, a game like this will involve complex code. Where possible, code should be split down into more modular (and hence reusable) units rather written in huge monolithic methods and functions. No, it's not inefficient. Modern compilers know far better than you do when to and when not to inline code. If in doubt, split your code up. Methods should not be more than about 50 lines, and functions should be no more than about 100.
+ Make your code readable! Add plenty of space. If an doubt, add a newline. Well-spaced code that splits up chunks of code according to their function is many times easier to read than huge, compressed blocks of code.
+ Code should be written with sensible use of the Object-Oriented (OO) paradigm. If using OO would not provide significant advantages to a more procedural style of coding, use the procedural style. OOP is not the glorious messiah of programming. If you misuse or overuse it, you _**will**_ find that most of your time is spent writing software interfaces, not software logic. Do yourself and everyone else a favour and stick to namespaced functions unless a class would make things significantly easier.
+ Where there's a compromise between readable code and performance, it's better to stick to the readable code unless the code would have a major impact on performance (i.e: it's part of the pathfinding algorithm, or it is run many times per tick).