# IDE

Development on this project should be done either on WebStorm from JetBrains, or on a text editor such as Atom. The reason why this project does not allow IDEs other than WebStorm relates to the .gitignore file. While text editors do not use additional files when creating a project, IDEs usually generate many metadata files which have no bearing on the project as a whole. When these files are pushed to the repository, they can clutter it up or even cause problems for other developers. This is where the .gitignore comes in. The .gitignore tells Git which files it should not upload to the repository. However, each IDE generates different metadata files, so the .gitignore has to be customized to match each IDE. Basically, the more IDEs being used by developers, the harder it is to manage the .gitignore properly.

TLDR - If you're going to use an IDE, use WebStorm.

For people who are not already familiar with development on a text editor, WebStorm is the recommended development environment for this project. WebStorm has a lot of powerful tools that will make life easier, such as Git integration and code completion.

[WebStorm - free for students](https://www.jetbrains.com/webstorm/)

[Atom - open source](https://atom.io/)