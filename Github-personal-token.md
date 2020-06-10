Integrations that have metrics attempts to read the metrics metadata list from the `metadata.csv` file in the Datadog web application repo. This requires read access to that repository and your Github Personal Token. If you are not a Datadog employee, please skip this step.

For more information on generating a token, see [Github's documentation](https://help.github.com/articles/creating-an-access-token-for-command-line-use/).

The following permissions are required for your github token that you generate

* [x] Repo
   * [x] repo:status
   * [x] repo_deployment
   * [x] public_repo
   * [x] repo:invite
* [ ] admin:org
   * [ ] write:org
   * [x] read:org
* [ ] admin:repo_hook
   * [ ] write:repo_hook
   * [x] read:repo_hook

After you've generated a token, add the following line to the `.bash_profile` in your home directory:

```
export github_personal_token=[paste access token here]
```

You should then run `source ~/.bash_profile` to reload the settings.

Update your Makefile.config to:

```
FETCH_INTEGRATIONS := true
```