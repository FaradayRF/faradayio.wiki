To manually unit test and provide code coverage report on a local computer, run the following command:

```
sudo .venv/bin/pytest --cov faradayio
```

## Submitting `coveralls` Build Manually
To submit a `coveralls` build manually, take note of the API token on the coveralls dashboard for the repository you are working with and use it in the following command:

```
COVERALLS_REPO_TOKEN=<insert API token here> coveralls
```