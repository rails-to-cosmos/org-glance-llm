# Model selection with a Codex profile

Suppose your saved Codex model is `saved-model`. Open a headline's session
menu with `l` and choose the `work` profile with `-P`. The model label now
reads `Model [codex-default]`. Press `c` to start a fresh session rooted in
the headline's directory with the model set by the selected profile.

The plugin supplies the session directory and label when it opens the
agnostic-llm menu. When the menu renders, the plugin passes the current
arguments to agnostic-llm's session option resolver and adds the `codex-`
prefix to the returned model or `default`. The launch resolves the model
from the same arguments. Choosing `-m` and entering `chosen` changes the
label to `Model [codex-chosen]` and sends `chosen` as the model override
to Codex.

Selecting the `default` profile keeps the same model selection rules and
uses the base Codex configuration. Clearing the profile selection restores
the saved model in the menu when there is no explicit model override.
Profile selection leaves the plugin's headline directory and naming rules
intact and does not change the saved default model.

- [Pinned menu integration](../../org-glance-llm.el)
- [Profile label regression](../../test/test-llm.el)
