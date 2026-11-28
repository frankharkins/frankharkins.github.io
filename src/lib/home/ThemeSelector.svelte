<script lang="ts">
    import clsx from 'clsx';
    export type Theme = 'Light' | 'Dark' | 'Default';
    type Props = {
      theme: Theme;
      className: string;
    }
    var { theme = $bindable(), className }: Props = $props();

    function toggle() {
      theme = getNext(theme);
    }

    const NEXT_THEME: { [t in Theme]: Theme } ={
      Light: 'Dark',
      Dark: 'Default',
      Default: 'Light',
    };

    function getNext(old: Theme): Theme {
      return NEXT_THEME[old];
    }
</script>

<button onclick={toggle} class={clsx('cursor-pointer group', className)}>
    <span class="hidden group-has-[:hover]:inline pr-[4px]">{theme}</span>
    <svg class="inline" width="1lh" height="1lh" viewBox="0 0 250 250" fill="none" xmlns="http://www.w3.org/2000/svg">
      <circle cx="125" cy="125" r="125" fill="var(--color-muted)"/>
      <mask id="mask0_1_2" style="mask-type:alpha" maskUnits="userSpaceOnUse" x="0" y="0" width="250" height="250" fill="#fff">
        <circle cx="125" cy="125" r="125"/>
      </mask>
      <g mask="url(#mask0_1_2)">
        <circle cx="115" cy="110" r="120" fill="var(--color-muted-extra)"/>
      </g>
    </svg>
</button>
