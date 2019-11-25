This guide is aimed at developers that do not have their programming workflow in place yet. Still, it is also interesting for developers interested in the workflows of their co-contributors.

# 1. Identify the feature you want to include
Developing the code further should always be based on an existing issue (a task). If that does not exist, create a new issue describing the feature that you want to integrate. This will give you a platform to discuss your changes with others. Assign yourself (your github account) to the issue.

![A new feature is always based on an open issue](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/0_Find_Issue.png)

# 2. Generate your code
Solve your issue in-code. Don't forget commenting. You should often re-run the tool or smaller batches of your code to track it's performance. Don't address too many issues at once, as to keep the readability of the code high.
![Edit the code](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/1_change_something.png)
![Often re-run the tool or test smaller batches of code](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/2_run_mvs_tool.png)

# 3. Write commit messages
Write commit messages (compare [CONTRIBUTING.md](https://github.com/smartie2076/mvs_eland/blob/dev/CONTRIBUTING.md)) for small, working batches of your code. This will make it easier for reviewers to assess the code you provide to the project. A good tool to write commit messages is [GitCola](https://git-cola.github.io/].
![Create commit messages (imperative) to make the review process easier](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/3_commit_change.png)

# 4. Run pytest to check your feature locally
![Run tests of your feature locally](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/4_run_pytest.png)

# 5. Push your tested code to the dev branch
![Push your tested code to the dev branch](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/5_push_to_github_branch.png)

Your feature now appears as a branch on github:
![Your feature now appears as a branch on github](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/6_branch_appears_in_repro.png)

# 6. Write a pull request
![Write a pull request](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/7_write_pull_request.png)
![Check that the tests run through in travis](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/8_travis_executes_pytest.png)
![Example of travis error](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/9_travis_failed.png)
![Find out the error that occurred in travis](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/10_checking_travis.png)
![Example of travis exiting successfully](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/11_travis_succeeded.png)

# 7. Review loop
![Another developer reviews code and comments](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/12_review_code_other_dev.png)

# 8. Another developer merges your feature
![Another developer merges feature into dev branch](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/13_merge_request_other_dev.png)

# 9. You delete the branch of your feature
![Branch of specific feature is deleted](https://github.com/smartie2076/mvs_eland/blob/dev/wiki_files/images/workflow/14_delete_branch.png)