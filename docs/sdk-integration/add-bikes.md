# Add Bikes

`BikeMatrix.addBikes()` adds one or more bikes to a shopper's Bike Lounge using their Bike Matrix IDs, then selects one of them as the current bike. The shopper doesn't need to open the Bike Selector or search for the bike.

Use it when you already know which bikes a shopper owns. For example:

- a customer account that stores the shopper's bikes
- a link from an email or campaign that includes a bike
- a service or workshop booking linked to a bike

### Quick start

```html
<script>
  document.addEventListener('DOMContentLoaded', async () => {
    const result = await window.BikeMatrix.addBikes([
      'e1c2e46c-135b-4193-8ecb-83d484aea574',
      '3be814d7-cd57-430f-86f0-7654b679ce19',
    ]);

    if (!result.success) {
      console.warn('Some bikes could not be added', result.errors);
    }
  });
</script>
```

After this runs, both bikes are in the Bike Lounge and the first one (`e1c2e46c-…`) is the selected bike. Compatibility labels and lists on the page update to match it.

### Before you call it

Bike Matrix must be initialised first, because `addBikes` uses your configured API key to look up bikes.

- **Loaded from the CDN:** Bike Matrix initialises itself when the page loads. Call `addBikes` after `DOMContentLoaded`, as in the example above.
- **Initialising it yourself:** wait for `init()` to finish first:

  ```js
  await window.BikeMatrix.init(config);
  await window.BikeMatrix.addBikes(bikeIds);
  ```

If you call `addBikes` before initialisation, or after `destroy()`, no bikes are added and every ID comes back in `errors`.

### Syntax

```ts
BikeMatrix.addBikes(bikeIds: string | string[]): Promise<AddBikesResult>
```

#### Parameters

| Name      | Type                   | Description                                                                                                    |
| --------- | ---------------------- | -------------------------------------------------------------------------------------------------------------- |
| `bikeIds` | `string` or `string[]` | One Bike Matrix bike ID, or a list of them. IDs are UUIDs, for example `e1c2e46c-135b-4193-8ecb-83d484aea574`. |

- Spaces around an ID are ignored.
- Duplicate IDs are only added once.
- A single call adds at most **20** bikes (see [Limits](#limits)).

#### Return value

A `Promise` that resolves to an object like this:

```ts
{
  success: boolean   // true only if every ID was added
  partial: boolean   // true if some bikes were added and at least one ID failed
  bikes: Bike[]      // the bikes that were added, in the order you passed the IDs
  errors: { bikeId: string, error: string }[]  // one entry per ID that failed
}
```

The promise doesn't reject when an ID fails. Check `success`, `partial` and `errors` instead.

| Outcome                       | `success` | `partial` | `bikes`                   | `errors`            |
| ----------------------------- | --------- | --------- | ------------------------- | ------------------- |
| Every bike added              | `true`    | `false`   | all bikes                 | empty               |
| Some bikes added, some failed | `false`   | `true`    | the bikes that were added | the IDs that failed |
| No bikes added                | `false`   | `false`   | empty                     | every ID            |

#### Errors

| `error`                                              | Cause                                                                                                     |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `Invalid Bike Matrix ID`                             | The value isn't a valid Bike Matrix ID (not a UUID, empty, or not a string). The API isn't called for it. |
| `Too many bike IDs: at most 20 can be added at once` | The ID came after the first 20 valid IDs in the call.                                                     |
| An API error, for example `error_get_bike_info`      | Bike Matrix couldn't find or load the bike.                                                               |

#### What happens when you call it

1. **IDs are checked.** Invalid and duplicate IDs are removed, and only the first 20 valid IDs are kept.
2. **Bikes are looked up.** Bikes already in the shopper's lounge are reused as they are. Bikes that aren't in the lounge yet are loaded from Bike Matrix.
3. **Bikes are saved.** Every bike that loaded is added to the Bike Lounge. A bike that's already there isn't duplicated.
4. **The first bike is selected.** The first ID in your list becomes the current bike. If that ID failed, the next bike that loaded is selected.
5. **Events fire** (see below), and compatibility on the page updates to the selected bike.

If every ID fails, nothing changes: the lounge and the current bike stay as they were and no events fire.

#### Events

`addBikes` fires the same events as adding a bike through the Bike Selector, so any listeners you already have keep working.

| Event          | When                                                                                                 | `detail`                                                                                                                   |
| -------------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `BikeAdded`    | Once for each bike that is **new** to the lounge. It doesn't fire for bikes that were already there. | `{ bike }`: the bike's key, name, brand, model, year, images, `isCustomBike` and `isSharedCustomBike`, among other fields. |
| `BikeChanging` | Once per call, before the selected bike changes                                                      | none                                                                                                                       |
| `BikeChanged`  | After the selected bike and the page's compatibility results have updated                            | none                                                                                                                       |

To read the selected bike once everything has updated, listen for `BikeChanged` and call `BikeMatrix.getCurrentBike()`.

```js
document.addEventListener('BikeAdded', (e) => {
  console.log('Added to lounge:', e.detail.bike.name);
});
```

### Examples

#### Add a single bike

```js
const result = await BikeMatrix.addBikes(
  'e1c2e46c-135b-4193-8ecb-83d484aea574'
);
```

#### Add a multiple bikes, with the main bike selected

Put the bike you want selected first:

```js
const { primaryBikeId, otherBikeIds } = customer.bikes;

await BikeMatrix.addBikes([primaryBikeId, ...otherBikeIds]);
```

#### Handle partial failures

```js
const result = await BikeMatrix.addBikes(ids);

if (result.success) {
  showMessage(`${result.bikes.length} bikes added to your Bike Lounge`);
} else if (result.partial) {
  showMessage(
    `${result.bikes.length} bikes added. ${result.errors.length} could not be found.`
  );
  console.warn(result.errors);
} else {
  showMessage('We could not add your bikes');
  console.error(result.errors);
}
```

### Limits

- **20 bikes per call.** Each bike that isn't already in the lounge is a separate request to Bike Matrix, so a single call is capped. Any valid IDs after the first 20 are returned in `errors`. To add more, call `addBikes` again with the rest.
