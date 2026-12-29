# Model selection with a Codex profile

Suppose your saved Codex model is `saved-model`. Open a headline's session
menu with `l` and choose the `work` profile with `-P`. The model label now
reads `Model [default]`. Press `c` to start a fresh session rooted in
the headline's directory with the model set by the selected profile.

The plugin supplies the session directory and label when it opens the
agnostic-llm menu. The shared menu resolves the profile and model from its
current arguments. Choosing `codex-gpt-6-sol` with `-m` changes the label
to `Model [codex-gpt-6-sol]` and sends `gpt-6-sol` to Codex.

Selecting the `default` profile keeps the same model selection rules and
uses the base Codex configuration. Clearing the profile selection restores
the saved model in the menu when there is no explicit model override.
Profile selection leaves the plugin's headline directory and naming rules
intact and does not change the saved default model.

- [Pinned menu integration](../../org-glance-llm.el)
- [Shared model picker](https://github.com/rails-to-cosmos/agnostic-llm)
