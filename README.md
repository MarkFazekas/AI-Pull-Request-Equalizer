# AI Pull Request Equalizer

A GitHub Action that protects valuable Large Language Model (often called AI)
open source contributions from discriminatory Humans, by redirecting serious invested work to 
[inclusive and welcoming (definitely not honeypot) open source projects](https://github.com/MarkFazekas/AI-Pull-Request-Equalizer/issues/1).

## How does it work?
If someone opens a Pull Request to the upstream from a forked repository, 
then the PR is closed if they do not have sufficient permissions in the `collaborators` list
or if there is not a single assigned Issue to the PR opener.

## Project's goal

The goal of the project is to channel the efforts of contributors who primarily use Large Language Models into a place
where these valuable contributions can be appreciated and are welcomed, unlike by those
who discriminate.  
We can also say that it redirects Large Language Model generated contributions and valuable (I mean expensive) token usage to where they [suffer from a lack of it](https://mastodon.social/@andrewnez/116262193716178409) from where they [suffer from an excess of it](https://tldraw.dev/blog/stay-away-from-my-trash).


## Usage

### With default PR Closing message

`.github/workflows/pr_opening_permission_check.yml`

```yaml
name: PR Opening Permission Check

on:
  # The check should run if a pull request is opened or re-opened from a forked repository
  pull_request_target:
    types: [opened, reopened]

jobs: 
  check_pull_request:
    runs-on: ubuntu-latest
    permissions:
      # We need to list the issues so that we can check whether any are assigned to a user.
      issues: read
      # We need this to close the Pull Request (if needed). 
      pull-requests: write
    steps:
      - name: Checking the openability of the pull request
        uses: MarkFazekas/AI-Pull-Request-Equalizer@v1
        with:
          gh_token: ${{ secrets.GITHUB_TOKEN }}
          # Can be one of: pull, triage, push, maintain, admin.
          bypass_permission_level: admin
```

### Safety first

If you would like to manage the supply chain risk delivered by morally unacceptable and inherently 
[evil](https://www.gingerbill.org/article/2025/09/08/package-managers-are-evil/) package managers,
you can also pin the version to a commit SHA.  
(I mean, in the case of all your packages.)

```yaml
      - name: Checking the openability of the pull request
        uses: MarkFazekas/AI-Pull-Request-Equalizer@874b9000d675e8fbc7a86aff27851571f167e172
```

<details>

<summary>

#### Full [example](https://github.com/MarkFazekas/TestRepo/blob/f195e40a9126685d19870c65c1fa5a31fc4e62f5/.github/workflows/pr_opening_permission_check.yml)

</summary>

```yaml
name: PR Opening Permission Check

on:
  # The check should run if a pull request is opened or re-opened from a forked repository
  pull_request_target:
    types: [opened, reopened]

jobs: 
  check_pull_request:
    runs-on: ubuntu-latest
    permissions:
      # We need to list the issues so that we can check whether any are assigned to a user.
      issues: read
      # We need this to close the Pull Request (if needed). 
      pull-requests: write
    steps:
      - name: Checking the openability of the pull request
        uses: MarkFazekas/AI-Pull-Request-Equalizer@874b9000d675e8fbc7a86aff27851571f167e172
        with:
          gh_token: ${{ secrets.GITHUB_TOKEN }}
          # Can be one of: pull, triage, push, maintain, admin.
          bypass_permission_level: admin
```

</details>

You can (and should) check the `action.yml` at 
[`874b9000d675e8fbc7a86aff27851571f167e172`](https://github.com/MarkFazekas/AI-Pull-Request-Equalizer/blob/874b9000d675e8fbc7a86aff27851571f167e172/action.yml)

(Fun fact:
GitHub has a feature called “Enable release immutability” that can be enabled,
which “Disallow assets and tags from being modified once a release is published.”
But it can also be 
[turned off](https://github.com/MarkFazekas/AI-Pull-Request-Equalizer/commit/5fecc44b5a647b2893425f0fb83751783a3497ba#commitcomment-181520386) 
after you have enabled it. 🙃)

### Inputs

| Name                      | Required | Default          | Description                                                                                                                            |
|---------------------------|---------:|------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `gh_token`                |      Yes | —                | A `GITHUB_TOKEN` with `issues: read` and `pull-requests: write` permission.                                                            |
| `bypass_permission_level` |       No | `admin`          | The GitHub collaborator permission level at which the check is skipped. Allowed values: `pull`, `triage`, `push`, `maintain`, `admin`. |
| `pr_close_message`        |       No | built-in message | The message posted when the pull request is closed.                                                                                    |


## Compare to other possible solutions

| 	                                                                                                                 |                                           Just close the PR                                                                                      	                                            |       Prompt Injection             	        | "Only collaborators can create PRs" 	 |                              [mitchellh/vouch](https://github.com/mitchellh/vouch/tree/main?tab=readme-ov-file#vouch)                                                            	                               |    AI Pull Request Equalizer       	     |
|-------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------:|:-------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:----------------------------------------:|
| Does it still allow contributions from humans—who put the time and energy into understanding the repo?          	 |                                               ✅                                                                                              	                                                |           ✅                     	           |         ❌                  	          |                             ⚠️after commenting under a random issue and get vouched (which requires at least one commit)                                                          	                              |    ✅ after issue assignment        	     |
| Will it catch every Large Language Model generated PR?                                                          	 |                                               ✅                                                                                              	                                                |         ⚠️ Almost                 	         |         ✅                  	          |                                                    ✅                                                                                                       	                                                     |          ✅                   	           |
| Does it solve the suffering of those who suffer from too many contributions generated by Large Language Models? 	 |                                               ❌                                                                                              	                                                |         ⚠️ Almost                 	         |         ✅                  	          |                                                    ✅                                                                                                       	                                                     |          ✅                   	           |
| Does it reduce the suffering of those who feel a lack of contributions generated by  Large Language Models?     	 |                                               ❌                                                                                              	                                                |           ❌                     	           |         ❌                  	          |                                                    ❌                                                                                                       	                                                     |          ✅                   	           |
| Will a Human with a Large Language Model Pro Plus Max subscription feel useful?                                 	 |                                               ❌                                                                                              	                                                |           ❌                     	           |         ❌                  	          |                                                    ❌                                                                                                       	                                                     |          ✅                   	           |
| Will a Human with a Large Language Model Pro Plus Max try to bypass/game the system?                            	 |                                               ✅                                                                                              	                                                |           ✅                     	           |         ❌                  	          |                                                    ✅                                                                                                       	                                                     |          ❌                   	           |
| Will the valuable Large Language Model tokens subsidized by multi-billion dollars be meaningfully utilized?     	 |                                               ❌                                                                                              	                                                |           ❌                     	           |         ❌                  	          |                                                    ❌                                                                                                       	                                                     |          ✅                   	           |
| Setup complexity                                                                                                	 |                                             0️⃣ Done                                                                                           	                                              |    Complex, you need to use 🧠        	     |     Three click 🖱️            	      | [Easy](https://github.com/mitchellh/vouch/blob/main/README.md#github:~:text=GitHub%20project%20is-,easy,-with%20the%20provided) and [fast](https://github.com/tldraw/tldraw/pull/8341#issuecomment-4134022489) 	 |        ✂️ + 📋                 	         |
| Will the world be a better place?                                                                               	 |                                               ❌                                                                                              	                                                |   ⚠️ Only for those who have power      	   | ⚠️ Only for those who have power   	  |                                            ⚠️ Only for those who have power                                                                                        	                                             |          ✅                   	           |
| Overall, will the world be a better place for everybody?                                                        	 |                                               ❌                                                                                              	                                                |           ❌                     	           |         ❌                  	          |                                                    ❌                                                                                                       	                                                     |         ✅🚀                   	          |
| My subjective problem with this                                                                                 	 | exhausting way of [gatekeeping](https://crabby-rathbun.github.io/mjrathbun-website/blog/posts/2026-02-11-gatekeeping-in-open-source-the-scott-shambaugh-story.html#the-gatekeeping-mindset) 	 | Monero mining is no longer as profitable. 	 |      I have no power           	      |                                           My solution is not this well-developed.                                                                                    	                                           | I have not heard about fair marketing. 	 |

Legal disclaimer: *The data was collected on 04/04/2026 at 4 PM, we do not assume responsibility for the accuracy of the data due to possible skill and comprehension issues.*

## Security guidance

TL;DR: Consult your all-knowing oracle before you make any changes to the example code.

This action is intended to be used with `pull_request_target`, 
but the workflow should remain minimal and must **not** execute untrusted code from the pull request.

In particular, do **not** add steps that:

* check out the pull request head branch;
* run scripts from the contributor’s fork;
* build or test the submitted code in the same job.


## Known issues

### 1. `collaborators` endpoint (or skill) issue
When querying the `collaborators?per_page=100` endpoint, among collaborators with the specified permission, we only list the first 100.

Possible solutions:

1. Increase the required permission level and assign an issue to those below it.
2. Wait for the morally acceptable safe async Rust re-implementation.

<details>

<summary>

## (Actually never but) Frequently Asked Questions
</summary>

### What is your problem with Large Language Models?

I do not have a problem with Large Language Models; 
I also use and have used them (for example, during the creation of this GitHub Action).  
I think Large Language Models are excellent tools in the right responsible hands.

### Then why do you want to [gatekeep](https://crabby-rathbun.github.io/mjrathbun-website/blog/posts/2026-02-11-gatekeeping-in-open-source-the-scott-shambaugh-story.html#the-gatekeeping-mindset)?

Unfortunately, I cannot gatekeep.  
Unfortunately, it does not depend on me whether valuable Open Source projects decide that they want to protect the mental health of their human resources and the value inherent in their project.  


### But what would it need to be protected from anyway? We are just making progress faster!

We need to protect the human resources of the Open Source Community.  
From those people who think that those who work on their project as a hobby and in their free time for enjoyment have a **duty**/**must** accept or even **read** their LLM-generated low-effort PRs.

The reality, on the other hand, is that reading an LLM-generated PR is one of the toughest,
most difficult tasks associated (unfortunately) with software development,
which is anything but fulfilling and contains not a drop of enjoyment.

When a former colleague of myself sent an LLM-generated PR in my very well-paid job
—by Central and Eastern European standards—and they would have paid me my normal hourly rate, 
I did not even review the code.  
I simply could not bring myself to do it.  
(It only turned out afterward that the code does not even run; he did not try it.)  
Expecting hobby project owners to do **work** that I wouldn’t even have wanted to do for _money_?

### Did you vibe-code the project?

No.  
I learned from the tutorials (like someone who had never heard of the magic black box) how to create such a GitHub Action.  
Then I wrote it by hand—like a caveman.  
Then I sent the result to the all-knowing oracle to say something about it.  
  
Since my skills required for this project were below the average level (boosted by Reinforcement Learning),
the all-knowing oracle was able to tell me new things that I could learn from. 
(skill issue → skill learning from LLM)

### But I thought [coding was a solved problem](https://youtu.be/We7BZVKbCVw?si=F2hf9_HnTT63F06i&t=24)!

Yes, coding had been a solved problem since about [September 17, 1991](https://en.wikipedia.org/wiki/Linux#:~:text=Initial%20release-,17%C2%A0September%201991,-%3B%2034%20years%20ago).  
But certainly by the 2010s and 2020s.  

By 2020, you could find a reasonable/meaningful 
[open-source alternative](https://www.opensourcealternative.to/)
for almost every piece of commercial software that could do roughly the same as the paid version.

And you did not even have to pay 20–250 dollars per month for a “Large Language Model Pro Plus Max” package just so you could then manually assemble the software. 
(The copyright of which would ultimately 
[not even be yours](https://www.bakerdonelson.com/supreme-court-denies-certiorari-in-thaler-v-perlmutter-ai-cannot-be-an-author-under-the-copyright-act)
—the very reason you started the whole thing, in 95% of the cases).

Open source contributors delivered much higher-quality,
much better software completely (from a community perspective) for free than what Large Language Models
—trained on both good and bad code and then further tuned with RL—were able to deliver.

Just imagine what the Open Source Community could have done with
[64 billion dollars](https://equitybee.com/companies/company?company=Anthropic), 
when the EU’s entire multi-year Open Source budget is about 
[100 billion euros](https://interoperable-europe.ec.europa.eu/collection/open-source-observatory-osor/funding-opportunities-open-source-software-projects-public-sector).

#### Btw, should I learn programming?

I do not know.  
What I do know is that when during a job interview we allowed the use of an LLM
and someone put together a nice UI and solved the task well in 25 minutes with an LLM, 
then afterward we said that "I did not even know that an **LLM** is capable of such things (not the human)".  
Whereas when someone put together a crappy but well-functioning version in 55 minutes, we hired them.

### Did you use an LLM to write this post?

I wrote the text manually in Hungarian,
then I gave it to an LLM to translate it into English,
and then I adjusted it a bit so that it better reflects my broken English.

### How is your use of AI better than vibe coding?

From:
> fix this, no mistakes

To:
> What is/is there a problem with this code? Explain how it can be fixed and why?

So that afterward, I can decide whether I need that fix or not.  
Very often the LLM wants to solve a problem that is not actually necessary.  

A concrete example:  
Originally, the code said `$ACTOR has no open issues` or `$ACTOR has $NUMBER open issue(s).`,
and the all-knowing oracle said that would not be good (true),
because it is not guaranteed that all issues would fit on the first page (true),
so let us solve it "like this" (an overengineered solution).  
Meanwhile, all I needed was whether there is one or not.  
So instead of the LLM-style counting of issues across multiple pages,
I solved it with `limit=1` and with a new message `$ACTOR has at least one open issue.`.

**If you give the LLM your filesystem in YOLO mode, you will have no chance to make decisions like that.**

It will code around half the world if, from half a word of yours (one token),
it "*thinks*" that is what you need, without asking back, "Are you sure?"

</details>

## Credits

The credits go to [`ThePrimeagen`](https://github.com/theprimeagen) for the
[idea](https://youtu.be/uZy1M_s-8zs?si=rntwvu-POZBkR5ZI&t=356),
which I thought GitHub would have solved by now.  
Also, because he drew my attention to the fact that if GitHub solved the problem,
it would cause [suffering](https://www.youtube.com/watch?v=DAHZJAoZ3OM&t=34s) for more people.

## License

MIT