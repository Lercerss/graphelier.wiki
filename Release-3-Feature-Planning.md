Based on user feedback from senior quantitative researchers at Squarepoint, we should decide where to put our efforts during Release 3.

# Features:
### Auto-play messages on the order book
Playback the changes to the order book as if they were happening in realtime, or at a variable speed.

### Tagging/labeling orders
Display tags/labels on some orders. The specific example brought up was tagging orders belonging to Squarepoint, with colors.

### Highlight order affected by the next upcoming message
While displaying the order book at a specific point in time, highlight the order that is going to be affected by the next message in time. We could do the same thing for the last message applied with a different highlight.

### Multiple instruments
Display multiple instruments at the same time. Potentially displaying both order books next to one another.

### Graph Overlays
Additional plots on the graph such as "book pressure", "imbalance", moving average, etc.

### Average book shape
Display average book shape as an overlay below the orders.

### Crossed-book (Auctions)
Support auctions, during which the bids and asks intersect. Unfortunately, our current data source does not allow us to support this.

# Improvements:
### Tools to navigate
Few examples:
- Jumps:
  - to a given time
  - to next message on a given order
  - to next change in top of book (best bid or best ask)
  - to next message with a given message type
  - to next message affecting a labelled order (see above)
- Search:
  - For an order id
  - For a given trade size (?)

### Layout changes
The message list takes up a lot of space inefficiently. We could move to the right of the order book component and resize the rest of the layout accordingly to make better use of vertical space.