# Building My Portfolio Website with AI

Building a personal portfolio website sounds fairly straightforward. Decide what to showcase, choose a design, write some HTML and CSS, and publish it.

But there is more to it than that.

When I started working on my portfolio, I had a rough idea of the sections I wanted, the kind of information I wanted to present, and the overall appearance I had in mind. What I did not have was a completely defined structure or a finished design.

I used AI throughout the process, from exploring layouts and generating code to refining individual pages. However, the website did not come together in one go. Several sections changed, some were combined, others were removed, and a few pages went through redevelopment even after they had been published.

That process made me realise something: building a website with AI is not just about getting code generated. It is also about knowing what to build, evaluating what has been generated, and deciding what needs to change.

## 1\. Starting with the Purpose, Not the Website

Before thinking about the design or implementation, I needed to establish what the website was supposed to represent.

I wanted a personal professional portfolio that brought together my education, experience, projects, technical interests, and other work. It was not intended to be a product website or a platform for selling services.

That distinction mattered because it influenced the information architecture. I wanted someone visiting the website to understand my professional background without having to navigate through several unrelated pages.

### The initial section structure

My initial plan was to have separate sections for:

- **Home:** An introduction and an overview of my professional identity.
- **Work Experience:** Professional roles, responsibilities, and experience.
- **Education:** Academic qualifications.
- **Recognition:** Achievements, certifications, and professional participation.
- **Blog:** A place to access my technical writing.
- **Hire Me!:** A section for professional opportunities and collaboration.
- **Contact:** Ways to get in touch.

At this stage, I was thinking about the information I wanted to include more than how the sections would work together.

As the website developed, I started reconsidering whether every category needed its own page.

For example, Work Experience and Education were closely related. Keeping them separate meant that someone interested in my professional background would have to move between two pages. I eventually combined them under a single **Career** section.

Similarly, I initially used the name **Hire Me!** for the collaboration section. As the purpose of that page became clearer, I changed it to **Let's Collab**. The latter felt more appropriate for a personal portfolio where professional conversations and collaborations could extend beyond a conventional hiring interaction.

The Recognition section also went through a change. It was initially planned as a separate page, with recognition, participation, certifications, badges, and verified credential profiles. Eventually, I decided that it did not need to occupy a dedicated position in the main navigation.

The Blog section also evolved in its presentation. Rather than maintaining a separate blog page within the portfolio, I chose to link directly to my Hashnode publication, **Let's Talk AI**.

Another example was Work With Me. I had explored it as a separate page and project, but its purpose overlapped with Let's Collab. Maintaining both would have introduced unnecessary duplication, so I consolidated the idea under Let's Collab and removed the redundant standalone pages.

These decisions gradually changed the original structure.

The important part was not simply reducing the number of pages. It was making sure that each remaining section had a distinct purpose.

## 2\. Translating Ideas into a Visual Identity

Once the structure started taking shape, the next challenge was deciding how the website should look.

I wanted something clean and professional, but I did not want it to look like a generic corporate template. Since this was a personal portfolio, the design needed to reflect a professional identity while still having some character.

I settled on a blue-based colour palette:

- Primary blue: `#244A63`
- Deep blue: `#203F56`
- Pale blue: `#E6F0F2`

I also wanted to avoid unnecessary visual clutter. The typography, spacing, colour combinations, and page layouts needed to work together rather than compete for attention.

This was one of the areas where AI-assisted exploration was useful.

Instead of treating the first suggested design as the final one, I could explore different layouts and refine individual elements. I could consider how the homepage should be arranged, how information should be grouped, and how the visual style should carry across the secondary pages.

But design suggestions still needed evaluation.

A layout could look attractive in isolation and still be unsuitable for the purpose of the website. A design that worked for the homepage might not work equally well for a Career or Contact page.

I therefore treated the visual direction as a set of decisions that needed to remain consistent across the website, rather than as a collection of independent page designs.

## 3\. From Design to Implementation

With the broad structure and visual direction established, I moved towards implementation.

The website was built using standard web technologies: HTML, CSS, and JavaScript. I chose a static website structure and used GitHub Pages for hosting.

One of the things I wanted to maintain was a reasonably organised codebase. As the number of pages increased, keeping all the styling in one place would have made the project harder to maintain.

The project therefore evolved towards a structure with separate HTML pages and page-specific CSS files.

For example:

```text
jahnvisikligar.github.io/
│
├── index.html
│
├── assets/
│
├── css/
│   ├── index_style.css
│   ├── career_style.css
│   ├── contact_style.css
│   ├── let-collab_style.css
│   └── lets-talk-ai_style.css
│
└── html/
    ├── career.html
    ├── contact.html
    ├── lets-collab.html
    └── lets-talk-ai.html
```

The homepage and secondary pages also needed different relative paths when linking their stylesheets.

For example, the homepage could reference its stylesheet as:

```html
<link rel="stylesheet" href="css/index_style.css">
```

A page inside the `html` directory would need to reference the same CSS directory differently:

```html
<link rel="stylesheet" href="../css/career_style.css">
```

These are small implementation details, but they matter when a project moves beyond a single HTML file.

### Keeping design decisions reusable

Another useful decision was defining the colour palette through CSS variables.

```css
:root {
    --primary-blue: #244A63;
    --deep-blue: #203F56;
    --pale-blue: #E6F0F2;
}
```

This made it easier to maintain the same colour values across different stylesheets.

Without reusable variables, changing a colour could mean searching through multiple files and updating individual declarations. Having a central set of values makes those changes more manageable.

The same principle applies to other design decisions: typography, spacing, button styles, and common layout elements should not be treated as unrelated choices on every page.

## 4\. Refining the Website Through Iterations

The first implementation was a starting point, not the finished website.

As I reviewed the pages, I began noticing differences in spacing, typography, alignment, and how individual sections were presented.

Some of these differences were expected because the pages served different purposes. Others made the website feel less consistent than I wanted.

This was where iteration became important.

### The homepage

The homepage needed to introduce the portfolio without trying to display everything at once.

I wanted it to communicate my professional identity and provide clear routes to the information that mattered.

Over time, the homepage was refined to include direct access to:

- Resume
- GitHub
- Thinking About Thinking profile
- Jahnvi Writes About AI

This kept the homepage focused while allowing the other platforms to provide more detailed information.

### Career

Combining Work Experience and Education into Career gave the professional background a more unified structure.

Rather than treating academic qualifications and employment history as unrelated destinations, the page brought them together under one category.

The challenge was to present both without making the page feel crowded or difficult to scan.

### Let's Collab

The change from Hire Me! to Let's Collab was not just a naming change. It also clarified the purpose of the page.

I wanted it to communicate openness to professional opportunities and collaboration without making the portfolio feel like a service-based business website.

It became a distinct page with its own layout and visual treatment.

### Contact

The Contact page had a more direct purpose: making it easy to get in touch.

Although its content was different from Let's Collab, it still needed to feel like part of the same website.

That became particularly important during the later redevelopment.

## 5\. Redeveloping Pages for Visual Consistency

One of the more recent changes involved revisiting the Career and Contact pages.

By this point, Let's Collab had become a useful visual reference for the website. I wanted the other pages to follow a more consistent approach to their headers, hero sections, spacing, and typography.

Rather than treating each page as an independent design, I used the existing Let's Collab layout as a reference while refining Career and Contact.

This involved reviewing elements such as:

- Header positioning and spacing.
- Hero section layout and typography.
- Consistent use of the colour palette.
- Alignment and spacing between page sections.
- Responsive behaviour on smaller screens.

The mobile layout needed separate attention as well. A page that looked balanced on a desktop could become cramped or awkward when viewed on a smaller screen.

For example, a two-column homepage layout can be changed into a single-column layout at a smaller breakpoint:

```css
@media (max-width: 800px) {
    .home-hero {
        grid-template-columns: 1fr;
        gap: 30px;
        min-height: auto;
    }
    .hero-quick-links {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}
```

The point of responsive design is not simply to make everything smaller. The arrangement itself sometimes needs to change so that the content remains readable and usable.

This redevelopment was also a reminder that finishing a page does not mean it can never be revisited. As the rest of the website evolves, earlier decisions may need to be reviewed.

## 6\. When the Generated Solution Needs Further Review

AI can make the initial implementation considerably easier, but generated code still needs to be evaluated.

There is a difference between code that works and code that is appropriate for the project.

For example, a generated page might render correctly but still have:

- Inconsistent spacing compared with other pages.
- A layout that does not adapt well to mobile screens.
- Redundant sections or navigation links.
- Styling that conflicts with existing CSS.
- File paths that do not match the project structure.
- Elements that look correct individually but do not fit the overall design.

These issues are not necessarily obvious from the first output.

This is why I found it important to review the existing implementation before making further changes. Generating additional code without understanding the current structure can introduce more inconsistencies instead of solving the original problem.

The same applies to design decisions. AI can suggest a layout, but it cannot automatically determine whether a section is necessary, whether two pages are redundant, or whether the website communicates the intended professional identity.

Those decisions still require judgement.

## 7\. Bringing Everything Together with GitHub Pages

Once the website and its structure were in place, I used GitHub Pages to publish it.

The source code is maintained in a GitHub repository, which also makes it possible to revisit the implementation and continue improving it.

This was useful because the portfolio was never intended to be a one-time project. My professional experience, projects, writing, and interests continue to evolve, so the website needs to accommodate those changes.

Having the source code organised in a repository makes future updates more manageable. It also means that the published website and the underlying implementation remain connected.

The current portfolio is available here:

- **Live website:** <https://jahnvisikligar.github.io/>
- **GitHub repository:** <https://github.com/jahnvisikligar/jahnvisikligar.github.io>

## 8\. What I Took Away from Building with AI

Looking back, the most significant part of this project was not the amount of code generated.

It was how the development process changed over time.

Initially, I was focused on creating individual sections and getting the pages implemented. As the website grew, the focus shifted towards how those sections related to one another.

Work Experience and Education became Career. Hire Me! became Let's Collab. Recognition no longer needed a standalone page. Work With Me was consolidated with Let's Collab. Later, the focus moved towards improving consistency across pages that had already been built.

These were not simply coding changes. They were decisions about structure, purpose, and usability.

AI helped me explore possibilities and move through implementation more efficiently. But the quality of the final website depended on reviewing those possibilities, identifying what was unnecessary, and refining what was already there.

I would describe the process as a continuous cycle:

**Define → Explore → Implement → Review → Refine**

The cycle did not end when the website was published. It continued as the requirements and design became clearer.

## Conclusion

Building my portfolio with AI gave me an opportunity to approach website development a little differently.

Instead of starting with a completely defined design and implementing it from beginning to end, I could explore ideas, test layouts, generate code, and refine the implementation along the way.

But the process also reinforced something important: AI-generated code is only one part of building a good website.

Understanding the purpose of the website, deciding what information belongs where, maintaining a consistent design, and knowing when to remove or restructure something are equally important.

The final result was not produced by a single prompt. It came together through multiple iterations and decisions, with AI assisting along the way.

And perhaps that is the more useful way to think about building with AI: not as a replacement for the development process, but as another tool within it.

## Project Resources

- **Portfolio:** <https://jahnvisikligar.github.io/>
- **Source code:** <https://github.com/jahnvisikligar/jahnvisikligar.github.io>
- **Let's Talk AI blog:** [Let's Talk AI](https://letstalkai.hashnode.dev/)

<div data-node-type="callout">
<div data-node-type="callout-emoji">🤖</div>
<div data-node-type="callout-text"><p><strong>A Note on AI Involvement</strong><br></p><p>This article was written with the help of AI, and that is intentional. The purpose was to demonstrate that AI can do more than generate code. It can also assist in writing articles, organising ideas, exploring solutions, and improving the way we approach our work.</p><p><br>The idea is not to replace human creativity or expertise, but to show how AI can be a useful tool in helping us learn, create, work more efficiently, and ultimately excel at what we do.</p></div>
</div>

