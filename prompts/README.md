# Prompts Registry 🛠️

Welcome to the prompts registry for the **MMS Documentation Team’s** tools repo. This registry serves as an initial checkpoint/guidance for AI usage in our CQA work, release tasks, etc. These sets of prompt MD files are fine-tuned to specific use cases, for example, some of them have been trained on specific PRs to give Claude Code the exact context. While they might not work in your set-up (because of the specific-ness), they can definitely serve as a guidance or as a template to work from.



### asciidoc-leveloffset-checker
This is a very specific agent for checking and fixing `leveloffset` leaks in ASCIIDoc files in OADP. Because we converted our callouts to the new format which heavily uses the `+` sign for formatting and continuation, there were multiple issues such as level offset leaks, nested `ToC`, build failures, and so on. 

To fix the root cause, this agent calls the `MMS-tools/scripts/check-leveloffset-leaks.sh` script to recursively check for the level offset leaks in a folder and fixes the leaks.


### callout-fixer
This agent converts the callouts in OADP from the older format to the new DITA compatible format. This agent is fine-tuned on OADP specific PRs and has a corresponding memory.md file to refer to each time the agent is invoked. The memory.md file contains context, specific examples, new patterns, rules, etc. for the agent to follow.


### short-description-writer
An agent to write abstracts/short description for our concepts, procedures, etc. Has speciifc rules and memory.md file to follow based on each iteration of fine-tuning the agent.


### redhat-style-guide-rules
A set of prompts to flag style guide violations in short description re-writes. This md file can be used by any agent/AI tool to verify if the short descriptions are compliant.


