<script lang="ts">
	import Link from "$lib/home/Link.svelte";
	import Li from "./Li.svelte";

	type Props = {
      title: string;
      index: number;
      description: string;
      links: { text: string; url: string }[];
      sourceLink?: string;
    };
    const { title, index, description, links }: Props = $props();

</script>

<Li className="my-4 p-6 pl-6 list-none border border-body shadow-[9px_9px_var(--color-muted)]" index={index}>
    <h3 class="text-title mb-1 font-bold font-(family-name:--font-main) text-sm">{title}</h3>

    <div class="mb-1">
        {description}
    </div>

    {#each links as { text, url }}
        <div>
            <Link href={url} className="text-sm after:[content:'_>'] hover:after:[content:'_->']">{text}</Link>
        </div>
    {/each}
</Li>
