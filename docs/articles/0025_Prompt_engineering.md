<!-- docs/articles/0025_Prompt_engineering.md -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 Sebastien Lenard <sebastien.lenard@gmail.com> and Contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->
<!-- Published: Dec 27, 2026 -->

# AI Prompt engineering ✨ is still key

Use RCFC or CREATE methods to state your task clearly and keep an AI from guessing your context. Example: I'm a restaurant owner who has to write a purchase order.

Using **RCFC**, I may prompt:
- Role: Seafood restaurant in Calgary, today is Dec 21, 2026
- Context: I threw away 50% of our stock of fresh fish last Saturday because we didn't sell enough. Attached are files with past weekend sales (51 units). Christmas sales are usually 50% above previous week.
- Task: Build the order to supplier Y to be sent today and products received next Friday, to avoid food waste.
- Format: Email text of the order.
- Constraints: Lower ordered quantities only for refs that sold fewer than 4 units.

AI chatbots are good at guessing what I don't say. However, their guess is often generic. They may miss my business-specific constraints.

Using prompt labels like Role-Context-Task-Format-Constraints, I can check if I haven't missed some critical context that AI needs to achieve the task as I expect it.

For a seafood restaurant, having enough fresh fish stock is essential to satisfy clients. Plus, I'm in Calgary: last minute purchase of fresh fish may be hard. Today's date, Dec 21, 2026, is an anchor to Christmas time, when sales may be higher and supply chains tighter. When I provide such info, I guide AI to the specific context of **my** business rather than the one next door.

That said, recent AI models may ask for more context without being prompted, because this requirement has been included in their training. Typically, bots won't invent inventory and past/forecast sales. But they might still miss my rules of business.

Format is also important: with a ready-to-send order email, I don't have to decode the lengthy explanations or to download and convert a workbook file.

Constraints help me remember business rules I want an AI to apply. Without them, AI might cut orders even for my best-sellers.

For more complex tasks, I could also use the **CREATE** prompt. The C, R, A, T is filled the same way as for RCFC, with additional info given in Examples and Extras:
- **Character**: same as Role
- Request: same as Context + task
- Examples: Threw away 10 Codfish units. Sold 3 units, new order 5 units.
- Adjustments: same as Constraints
- Type: same as Format
- Extras: Add a brief note explaining your calculations.

Examples help AI to understand my rules. Note that my prompt is incomplete: (1) an example of an item with sales above 4 units is missing and (2) it's unclear if fewer than means fewer or equal or not (AI will guess it for me).

Extras allow you to ask the AI for additional info that is not part of the final doc I want generated.

Beyond the hype of 2024, prompt engineering has been there since humans first interacted with machines. While AI models can produce acceptable results without structured prompts, RCFC and CREATE are still of great help to reach your goal when using generative AI.
