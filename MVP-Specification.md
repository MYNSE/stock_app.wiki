# Stocks

Functionality
 - User can create stock categories
 - User can add stocks AND fixed interest rate assets

UI
 - 2 tabs on the sidebar: stocks and GD parameters
 - Button to create new stock/fixed rate/category
 - User can click and drag to reorder stocks, and to put them into categories
 - Each stock will have an editable input box where you can enter the portfolio percentage that you would like. I think we should have a slider to also work with this box.
   - if you move the slider, the other sliders will move in unison to make the entire portfolio adjust to add up to the same amount as before
   - this amount could technically be more than 100% if the user messes with the manual input but its ok, maybe we'll show a warning if the thing adds up to more than 100%.

# Gradient Descent tab

Functionality
 - Ability to adjust gain on the following losses:
   - Expected value
   - Variance
   - Max proportion(+ upper bound)
   - Category/individual stocks: (+ bound, + L2 vs bound only)
 - Ability to run the GD algorithm for 1000 iterations

UI
 - GD will auto-adjust the weights on the "stocks" tab 
 - Gain values and upper bound have input fields
 - L2 vs bound will be a dropdown menu with these 2 options
 - "Run" button that auto-adjusts proportions on stocks page
   - A plot will pop up after showing how much each thing contributed to the final error

# Widget: Var/Exp
Functionality
 - literally just list variance(std) and expected gains for the portfolio, in text for now.

UI
 - Let's just use grid for now, with fixed positioning and variable sized widgets.

# future plans
 - dropdown at top of stocks tab to create and select multiple portfolios(low prio, we can just do the below idea)
 - var/exp becomes a plot that shows potential returns of different portfolios, everytime you calculate the var/exp it goes on the plot.
   - we could also have it go on a table, so you can import the portfolio and it auto-sets the allocations based on the saved values
 - we need to think about having multiple users on the site at some point