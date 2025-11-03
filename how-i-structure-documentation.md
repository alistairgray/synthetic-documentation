# Iterations towards finding the right balance

## First iteration: Long form tutorials

Originally, when I began technical writing, I assumed that the readers just needed single, long tutorials with hyperlinks on the sidebar navigation menu. But what this resulted in was tutorial fatigue. As the tutorials were long, it seemed like they would take an exorbitant amount of time to complete.

The other issue with longer tutorials is finding the information for a specific context. For example, if you want to learn how to authenticate with the app or service, that may be hidden within the steps of the large tutorial, making it difficult to find.

| Structure              | Sub Structure |
| :--------------------- | :------------ |
| Service / Product Name |               |
|                        | Introduction  |
|                        | Prerequisites |
|                        | Step 1        |
|                        | Step 2        |
|                        | Step 3        |
|                        | Step 10+N     |

## Second iteration: Shorter, nested tutorials

To manage the longer tutorials, I decided to split them up. This improved the perception of time investment in a tutorial and it allowed for searching to have better results.

| Structure              | Sub Structure | Nested Page | Nested Page | Nested Page |
| :--------------------- | :------------ | :---------- | :---------- | :---------- |
| Service / Product Name |               |             |             |             |
|                        | Introduction  |             |             |             |
|                        | Prerequisites |             |             |             |
|                        | Step 1        |             |             |             |
|                        |               | Step 2      |             |             |
|                        |               |             | Step 3      |             |
|                        |               |             |             | Step N      |

## Third iteration: Shorter, nested tutorials split by context

In the original architecture, the tutorials were split by service. That made sense for engineers who knew the platform well enough, but for first timers it made the challenge more daunting. To fix this, I experimented with several designs and workshopped them with our customers.

Within the Space industry, companies will have different stages of their missions, each with their own specific steps. Essentially they had context specific actions, that I could replicate within the documentation structure. This meant that engineers no longer had to context switch between services and click through the different steps, but instead they could just stay within their mission stage and follow each tutorial.

| Structure             | Substructure  | Nested Pages   |
| :-------------------- | :------------ | :------------- |
| Launching a satellite |               |                |
|                       | Run Tests     | Step 1, 2, 3 N |
|                       | Plan          | Step 1, 2, 3 N |
|                       | Send Commands | Step 1, 2, 3 N |