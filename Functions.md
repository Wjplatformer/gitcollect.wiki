## Here are all of the functions for gitcollect

1. Getting the repo's description

        repo_desc("repo_link")

2. Getting the number of stargazers for a repo

        repo_stargazers("repo_link")

3. Getting the number of issues open in a repo

        issues_open("repo_link")

4. Getting the number of issues closed in a repo

        issues_closed("repo_link")

5. Getting the number of pull requests open in a repo

        pr_open("repo_link")

6. Getting the number of pull requests closed in a repo

        pr_closed("repo_link")

7. Getting the number of branches a repo has

        branches("repo_link")

8. Getting the number of tags a repo has

        tags("repo_link")

9. Getting the date, commit name and the user who had committed the most recent commit to a repo

        recent_commit("repo_link")

10. Getting the license type of a repo

        license("repo_link")

11. Getting the forks for a repo

        forks("repo_link")

12. Getting the default branch for a repo

        default_branch("repo_link")

13. gets the number of releases for a repo

        releases("repo_link")

14. Getting contributions for a github user

        commits("github_user", int(year))