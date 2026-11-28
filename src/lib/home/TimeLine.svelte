<script lang="ts">
	import clsx from "clsx";
	import Li from "./Li.svelte";

	type Event = {
      title: string,
      employer: string,
      timePeriod: string,
      description: string,
    }
    const { events }: { events: Event[] } = $props();
</script>

{#each events as event, index}
    <Li
      className="relative first:mt-6"
      index={index}
    >
        <div
          class={clsx(
            "absolute w-px -left-2.75 top-[1lh] bg-body",
            {
              "h-[calc(100%-1lh)]": index+1 == events.length,
              "h-[calc(100%-1lh+25px)]": index+1 !== events.length,
            }
          )}
        >
        </div>
        <h3 class="text-title font-(family-name:--font-main)">{event.title}</h3>
        <div>{event.employer}</div>
        <div>{event.timePeriod}</div>
        <p
          class={clsx(
            "mt-2",
            { "mb-6": index+1 !== events.length }
          )}
        >
            {event.description}
        </p>

    </Li>
{/each}
<Li
    className="mb-6"
    index={events.length}
></Li>
