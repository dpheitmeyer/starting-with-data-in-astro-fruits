# Using Data with Astro

This illustrates how we can use JSON data with Astro.

## apples.json

We start with a simple example.  See the `index.astro` page and the `data/apples.json` files.

Some key aspects area:
- import the JSON file
```
import { apples } from "../data/apples.json";
```
- use the map() to iterate over an array
```
	{
		apples.map((fruitType) => {
			return <p>{fruitType.toUpperCase()}</p>;
		})
	}
```
## fruits.json

Here we have a more complex structure, but in `index.astro` we work with it in a similar way.

To create HTML pages based on the data, we'll use `fruits/[fruitType].astro`
A key aspect here is the `getStaticPaths()` which is how we tell Astro the pages to create and what data to provide for each page.
```
export async function getStaticPaths() {
  return fruits.map((fruit) => ({
    params: { fruitType: fruit.type },
    props: { fruit },
  }));
}

const { fruit } = Astro.props;
```
The `getStaticPaths()` function returns an array of two items, and it looks something like:
```
[
    {params: "apples", props: APPLES_OBJECT },
    {params: "oranges", props: ORANGES_OBJECT }   
]
```
So, we get two pages, and for each of those pages we have the `fruit` property which is the corresponding specific fruit object.
```
    {
      fruit.varieties.map((v) => {
        return <div class="fruit">{v}</div>;
      })
    }
```
## Starting
```
npm install
npm run dev
```