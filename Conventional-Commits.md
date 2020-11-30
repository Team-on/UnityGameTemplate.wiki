It's not required, but you can use **Conventional Commits** for faster changelog creation.

Read more here: https://www.conventionalcommits.org/en/v1.0.0/  
Also you should know about semver: https://semver.org/  
Changelogs: https://keepachangelog.com/en/1.0.0/

Your git history and [custom changelog](https://github.com/Team-on/UnityGameTemplate/wiki/Build-manager) can be used to create Changelog and ReadMe files for your game.

----

The commit message should be structured as follows:
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

in Changelog.txt it will look like this:
```
optional scope:
<type>: <description>
<type>: <description>
...
```
```
UI:
feat: player healthbar
fix: button onclick sounds
...
```

---

Recommended types(based on [Angular](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)): 
| Type | Description | Changelog parsed? | Additional info |
| --- | --- | --- | --- |
| build | Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm) | No |
| ci| Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs) | No |
| docs | Documentation only changes | No |
| feat | A new feature | Yes | Group by *optional scope*
| fix | A bug fix | Yes | Group by *optional scope*. If no scope specified, it would be group in *Bug Fixes*
| perf | A code change that improves performance | Yes | Group in *Optimizations*
| refactor | A code change that neither fixes a bug nor adds a feature | No |
| revert | Commit that reverts a previous commit | No | 
| style | Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc) | No |
| test | Adding missing tests or correcting existing tests | No |
| chore | routine work | No |

---

Recommended optional scopes: 
| Type | Description |
| --- | --- |
| Achievements | Changes related to Achievements |
| General Gameplay | Gameplay changes |
| Level Design & Environments | Changes related to Level Design & Environments |
| Art & Visual FX | Changes related to Art & Visual FX |
| Menus & UI | Changes related to Menus & UI |
| Music & SFX | Changes related to Music & SFX |
| Voice & Narrative | Changes related to Voice & Narrative |
| Miscellaneous | Small changes |
| Bug Fixes | General bugfixes |