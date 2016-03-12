Pull Request 是版本資料的"拉回請求"

Using pull requests

Pull requests let you tell others about changes you've pushed to a repository on GitHub. Once a pull request is sent, interested parties can review the set of changes, discuss potential modifications, and even push follow-up commits if necessary.

This guide walks through the process of sending a hypothetical pull request and using the various code review and management tools to take the change to completion.

<a href="https://help.github.com/articles/using-pull-requests/">其他來自 Github 的參考資料</a>

The term “pull requests” comes from the distributed nature of how many open source projects organize themselves. Instead of just pushing your changes into the repository (like you would do with a centralized repository, e.g. with Subversion), you are publishing your changes separately and ask the maintainer to pull in your changes. The maintainer then can look over the changes and do said pull.

A pull request is when a contributor that does not have push access to a repository wants to submit code for inclusion in the project. For instance, if you have a project on github and you are the only person with commit rights and I want to include code in your project what do I do?

I'll fork your github repository and create a new branch for my work. Once I'm happy with the current implementation I'll send you a request to git pull my branch into your repository (since I don't have rights to push directly). When you do git pull you have the option of which branch to pull and where you want to pull to. Perhaps you don't want to pull directly into your master branch but into some other branch to examine the code.

有關 git request pull: http://git-scm.com/docs/git-request-pull

其他說明: http://oss-watch.ac.uk/resources/pullrequest

團隊成員間採用 pull request 協同: http://codeinthehole.com/writing/pull-requests-and-other-good-practices-for-teams-using-github/

如何提升 pull request 效益: http://blog.ploeh.dk/2015/01/15/10-tips-for-better-pull-requests/

Github 如何利用 pull request 開發新功能: https://github.com/blog/1124-how-we-use-pull-requests-to-build-github