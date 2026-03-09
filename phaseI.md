# Phase I: Analyzing Users, Competitors, and Initial Designs

## Introduction

Early computer science students often face a steep and intimidating learning curve when introduced to terminal based text editors like Vim. This struggle frequently leads to academic friction in systems programming courses. The focus of this work interval is to evaluate current educational tools and understand the specific points of frustration that prevent students from moving beyond basic text editing into efficient development.

## Methods

Competitive Heuristic Evaluation: We audited the OpenVim interactive tutorial using Nielsen’s usability principles. We specifically focused on how the system communicates its current state and prevents errors during the learning process to see if it meets the needs of a novice.

Observational User Testing: We watched three university students attempt to navigate a file and edit text using a standard terminal environment. We recorded where they stalled, which commands caused confusion, and how often they had to resort to external search engines to finish a simple task.

## Findings

Heuristic Evaluation: We discovered that existing tools often fail to provide a clear exit strategy for users who accidentally enter the wrong mode. There is also a significant lack of immediate feedback when a user makes a mistake in a complex command sequence, leaving them unsure of what went wrong.

User Testing: Students consistently expressed a fear of losing work or being unable to return to a stable state once they left a standard text editor. Most participants relied on basic arrow keys rather than efficient Vim motions because they lacked a low pressure environment to build the necessary muscle memory.

## Conclusions

The findings suggest that a successful tool must prioritize visibility of system status and easy error recovery. We recommend implementing a persistent mode indicator that changes the visual theme of the site to drastically reduce mode confusion. Additionally, we propose an adaptive drill system that mirrors the flow of a typing tutor to turn command memorization into a game. Future work should focus on integrating these visual cues into a seamless sandbox that feels like a real terminal but acts like a supportive coach.

## Caveats

This research was limited to a small group of students from a single academic department which might not represent all learner backgrounds. We also assumed that a web based interface is the best medium for this training, though some users might prefer a native application. Finally, our research does not yet account for how different keyboard layouts might impact the speed of learning these specific command patterns.