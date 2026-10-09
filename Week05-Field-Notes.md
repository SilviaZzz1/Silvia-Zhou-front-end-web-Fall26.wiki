This week I realized that responsive design is not just about making everything smaller when the browser gets smaller. Sometimes the relationship between elements needs to change completely.

When I resized my Week 04 page, I noticed that the horizontal layout worked well on a larger screen, but when the window became narrow, everything started to feel crowded. Instead of just making each element smaller, I used a media query to change the layout from a row to a column.

@media (max-width: 700px) {
  .places {
    flex-direction: column;
  }
}

I tested different browser widths and realized that 700px isn’t automatically the “correct” breakpoint. The breakpoint depends on when my specific layout starts to look uncomfortable or break.

I also learned that not everything needs a media query. Things like max-width: 100%, flexible widths, and flex-wrap can already make a layout adapt as the available space changes.

Another thing I found interesting was :hover. Before, I mostly thought about CSS as controlling how something looks, but now I can use CSS to describe how something responds when a visitor interacts with it. Adding a transition also made the change feel much smoother instead of suddenly switching between two states.

The biggest difference I noticed this week was between shrinking a layout and actually redesigning its relationships. A responsive page doesn’t have to look exactly the same at every size. It can reorganize itself depending on the conditions.