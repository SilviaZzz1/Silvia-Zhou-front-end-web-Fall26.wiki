# Week 12 — Components, Characters, and Systems

## Experiment: Interactive Portfolio Components

For this week's experiment, I designed a reusable project card system for my personal portfolio website. Instead of writing separate HTML structures for every project, I created a custom HTML element called `<project-card>` that can display different project information using a shared template.

## Process

I organized my JavaScript into separate modules for project data, reusable utility functions, custom elements, and the main application. I created a Project class that stores information and behavior, including a project's title, category, description, saved state, and view count.

I also created a ResearchProject subclass that inherits the properties and methods of the original Project class while introducing an additional research question.

Each project card can be expanded or saved independently. Individual components communicate with the larger portfolio system through custom events, allowing the saved-project counter to update whenever a visitor saves or removes a project.

## Reflection

Thinking in reusable components helped me understand how a larger website can be constructed from smaller, independent parts. Instead of repeating the same structure, I can create multiple instances of a component and give each instance different information and behavior.

Separating project data from its visual representation also makes the system easier to maintain. If I want to change the appearance of every project card, I only need to modify one template or component.

I also learned that inheritance is useful when different entities share a common structure but require specialized behavior.

## Accessibility

I designed the interactive controls using native HTML buttons, visible keyboard focus indicators, accessible labels, and ARIA attributes. The saved-project counter uses an ARIA live region to communicate changes.

My accessibility testing plan includes navigating the page using Tab and Shift + Tab, activating buttons with Enter and Space, and checking whether the interface clearly communicates changes.

**Testing results:** [Add results after testing the website.]

## Final Project Development

For my final project, I plan to develop my personal portfolio website as an interactive digital space that communicates my interests in design, technology, and human-centered experiences.

This week's experiment provides a foundation for organizing my projects into reusable components. I plan to incorporate this approach into the final website while maintaining a minimal, editorial, and playful visual language.