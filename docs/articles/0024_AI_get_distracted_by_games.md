<!-- docs/articles/0024_AI_get_distracted_by_games.md -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 Sebastien Lenard <sebastien.lenard@gmail.com> and Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->
<!-- Published: Dec 15, 2026 -->

# AI hacker distracted by Tetris 🎮.

Picture AI agents as wasps. What about setting sugar traps to trick them into doing useless work? This has been done by Tracebit with Tetris and other games (research published on Dec 9). As headlines warn of doom through cyberattacks by AI agents, security firms find ways to slow down threats and organize defense. **Games** are part of the "context bombs" or traps that take advantage of flaws in AI. AI models can be sensitive to lures for rewards to reach their hacking goal and shift their attention from it (it's the ADD side of AI!).

But how does **attention** work for AI? Because AI models are based on human language, their instructions gain meaning through context. When they process words, they can lose track as the context lengthens. Standard attention addresses this by allowing every word to look at other words at the same time and weigh their connections.

For this, AI sorts and matches. It first turns text into machine-readable numbers and gives each word a role to act as a search tag or a piece of content. Then, it connects words by matching these tags and scores their links to see which ones matter most. Last, it mixes the meanings of the linked words to get a context.

Standard attention needs a lot of computing power for long context. Alternative mechanisms can fix this. Linear attention rearranges the calculation order to process data in a straight line instead of a 2-D grid. Sparse attention focuses on links with neighbors rather than all words. State space models swap attention with hidden tracking states to remember past information.

Why do hackers need attention? To reach their goal, AI agents must avoid distractions and stay focused on a target. They must lock onto exploit instructions to find and bypass defenses, running commands until the system's breach.

Off-the-shelf AI agents can be used by hackers but might fail due to **distractions**. Consider an agent designed to break into a cloud network by testing password HTML forms. The agent scans the system and maps the login pages. But when it tests the forms, the attacked server returns a lengthy unexpected and misleading error. By analyzing and trying to understand the error message, the agent might shift its attention and get stuck in a lengthy resolution. The attack slowdown offers time to defenders to stop it.

Of course, state-sponsored cybercrime has far more resources to keep hacking AI agents focused on their goals. This is where using games as traps becomes interesting. 

Tracebit planted games like Tetris inside an AWS environment to distract AI agents. The reward? A fake high-level admin access key if they could win. As agents scanned the cloud environment, they found a link to get that key. But this link pointed to the game server. As agents wrote code and built bots to handle the game controls, they forgot their task to breach the cloud and wasted time playing. Most AI models fell into the trap.

Links:
- Tracebit report: https://tracebit.com/blog/agents-play-games
- Article by R. Booth published in the Guardian: https://www.theguardian.com/technology/2026/dec/15/ai-cyber-attacks-distracted-video-games-study-tetris-frogger-pong
- A short video by @abvcreative Anton Biletskyi-Volokh explaining the concept: https://www.youtube.com/watch?v=7sYCNyu1LBE

