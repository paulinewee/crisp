# crisp ui

intentional principles for design and engineering

## philosophy

slop comes from excess, spray, and incoherence: using anything for any purpose.

i have the opposite approach to working with ui + ai: i exert extreme dominium, control, or boundaries. the best designers are auteurs and control freaks. they're sticklers for something. this is what i'm a stickler for.

"good ui" looks like it all looks the same, but the best software designers all have their tics, the same way programmers all have their niche programming opinions. so any taste you inherit will reference someone's view of the world.

if you use this, you're drawing from my convictions about what crisp ui looks and feels like. here are some of my values:

1. priorities. every screen is ultimately leading you to at maximum 1-2 insights or actions. what are they? the answer should explain itself at first squint.
2. less is always more. i want user action to reveal detail, but i don't tell when i can show or say it more succinctly
3. consistency matters, brand matters, and cleanliness matters. design is hygiene
4. i tend to reference editorial design, which is high-concept. it often uses the spaces / areas of the page strategically, ie grids, quadrants, and negative space. to me it's fresh and bright and catches the eye, allowing the user to notice the beauty of the software again instead of having their eyes glaze over the same old layout patterns
5. like a closet, many things will be standard, reliable, and of high quality, and occasionally you should have a few statement pieces. i design around these things
6. handle accessibility, alt text, and designing for a wide range of possible states including edge cases and errors. design with the default assumption that at least half of your audience will not be on a happy path but should still have a good time
7. ornamentation is not an excuse for a lack of clarity. be direct. set user expectations and treat users as intelligent; your software is no different from a cafe or a store or a book, it is another surface of the world and people will struggle most when you don't make it clear what the expectations are and how the environment is designed

## install

pick one. run the command from your project, then choose your coding agent. the [skills cli](https://github.com/vercel-labs/skills#install-a-skill) installs crisp-ui for that project. add `-g` to use it across projects.

1. **npm** `npx skills add paulinewee/crisp`
2. **pnpm** `pnpm dlx skills add paulinewee/crisp`
3. **yarn (2+)** `yarn dlx skills add paulinewee/crisp`
4. **bun** `bunx skills add paulinewee/crisp`
5. **ask your agent** “install the crisp-ui skill from https://github.com/paulinewee/crisp for this project.”

### install for a specific agent

already know where you want it? run one of these from your project.

1. **claude code** `npx skills add paulinewee/crisp -a claude-code`. then try `/crisp-ui review this screen`.
2. **codex** `npx skills add paulinewee/crisp -a codex`
3. **cursor** `npx skills add paulinewee/crisp -a cursor`
4. **gemini cli** `npx skills add paulinewee/crisp -a gemini-cli`
5. **github copilot** `npx skills add paulinewee/crisp -a github-copilot`
6. **openclaw** `npx skills add paulinewee/crisp -a openclaw`

for another agent, find its name in the [supported agents list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) and use it after `-a`.

### other setups

1. **claude.ai** from a git clone of this repo, run `git archive --format=zip --prefix=crisp-ui/ -o crisp-ui.zip HEAD SKILL.md`. then [upload the zip as a custom skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude).
2. **custom orchestrator** give the agent that builds or reviews the ui the contents of [SKILL.md](SKILL.md) as task instructions. if a planner hands the work to another agent, include the instructions in that handoff.

<details>
<summary>manual install for codex</summary>

from a local copy of this repo, run:

```sh
mkdir -p ~/.agents/skills/crisp-ui
cp SKILL.md ~/.agents/skills/crisp-ui/
```

</details>

## use

give your agent a screen, a component, or a screenshot. say what the person using it came to do. in codex, start with `$crisp-ui`. here are a few prompts you can steal.

1. **review a screen.** “$crisp-ui look at this billing dashboard. can you tell what's overdue at first squint? give me the two changes you'd make first. leave the code alone.”
2. **build from scratch.** “$crisp-ui build an invoice detail page. lead with the amount due and the due date. make ‘pay invoice’ the primary action. keep the receipt one click away.”
3. **edit what’s there.** “$crisp-ui tighten this settings page. cut any subtitle that repeats its heading. keep the warning that tells me who loses access if i turn sharing off.”
4. **try another layout.** “$crisp-ui these four cards all look equally important. mock up two versions of this report. lead one with the key number and the other with the trend. use the same data in both.”
5. **check the rough edges.** “$crisp-ui try this checkout on a narrow screen with a long email and a declined card. can i find the error, fix it with a keyboard, and retry without losing what i typed? fix what gets in the way.”
