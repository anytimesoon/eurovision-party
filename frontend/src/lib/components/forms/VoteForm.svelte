<script lang="ts">
    import {VoteModel} from "$lib/models/classes/vote.model";
    import {onMount} from "svelte";
    import {currentUser} from "$lib/stores/user.store";
    import {voteOptions} from "$lib/models/classes/voteOptions.model";
    import Spinner from "$lib/components/Spinner.svelte";
    import {formButtonState} from "$lib/models/enums/formButtonState.enum";
    import {VoteSingleModel} from "$lib/models/classes/voteSingle.model";
    import {voteEP} from "$lib/models/enums/endpoints.enum";
    import {put} from "$lib/utils/genericFetch";

    const scoringTips = {
        Song: "How catchy are the melody and lyrics? Would you listen to the song again?",
        Performance: "How well do the live vocals, choreography and stage presence sell the song?",
        Costumes: "How do the outfits and styling fit the song and its performers?",
        "Staging and Props": "How do the set, lighting, effects and props bring the act to life?"
    }

    interface Props {
        vote: VoteModel;
        catName: keyof typeof scoringTips;
        countrySlug: string;
        updateVote: (vote: VoteModel) => void;
    }

    let {
        vote,
        catName,
        countrySlug,
        updateVote
    }: Props = $props();
    const localOptions = voteOptions.slice()
    let isFetching:boolean = false
    let cat:string = $state()
    let score:number = $state()
    let icon:string = $state()
    let formState = $state(formButtonState.ENABLED)
    const tipId = $props.id()
    let tip = $state<"preview" | "pinned" | null>(null)
    let showBelow = $state(false)

    const previewTip = (button: HTMLButtonElement) => {
        showBelow = button.getBoundingClientRect().top < 90
        tip ??= "preview"
    }

    const submit = async (newValue: number) => {
        formState = formButtonState.SENDING

        const newVote = await put<VoteModel, VoteSingleModel>(
            voteEP.UPDATE,
            new VoteSingleModel(
                $currentUser.id,
                countrySlug,
                cat,
                newValue,
            )
        ).then(res => VoteModel.deserialize(res))
        updateVote(newVote)
        formState = formButtonState.ENABLED
    }

    onMount(() => {
        switch (catName) {
            case "Song":
                score = vote.song
                icon = " 🎤"
                cat = "song"
                break
            case "Performance":
                score = vote.performance
                icon = "💃"
                cat = "performance"
                break
            case "Costumes":
                score = vote.costume
                icon = "👘"
                cat = "costume"
                break
            case "Staging and Props":
                score = vote.props
                icon = " \t🎆"
                cat = "props"
                break
        }
    })

    $effect(() => {
        if(vote) {
            switch (catName) {
                case "Song":
                    score = vote.song
                    break
                case "Performance":
                    score = vote.performance
                    break
                case "Costumes":
                    score = vote.costume
                    break
                case "Staging and Props":
                    score = vote.props
                    break
            }
        }
    });

    let shouldRotate = $derived(formState == formButtonState.SENDING ? "animate-spin" : "")
</script>

<svelte:window onkeydown={(event) => {
    if (event.key === "Escape") tip = null
}}/>

<div class="py-5">
    <h3
        class="relative flex items-center justify-center gap-1 text-center text-xl min-[360px]:text-2xl"
        onpointerleave={() => {
            if (tip === "preview") tip = null
        }}
    >
        <span class="text-4xl">{icon}</span>{catName}
        <button
            type="button"
            class="flex size-9 shrink-0 items-center justify-center rounded-full bg-transparent
                   p-0 text-base font-bold text-typography-main focus-visible:outline"
            aria-label="How to score {catName}"
            aria-describedby={tipId}
            onpointerenter={(event) => {
                if (event.pointerType === "mouse") previewTip(event.currentTarget)
            }}
            onfocus={(event) => previewTip(event.currentTarget)}
            onblur={() => tip = null}
            onclick={(event) => {
                event.currentTarget.focus({preventScroll: true})
                tip = tip === "pinned" ? null : "pinned"
            }}
        >
            <span class="inline-flex size-5 items-center justify-center rounded-full border border-current">?</span>
        </button>
        <span
            id={tipId}
            role="tooltip"
            hidden={!tip}
            class="absolute inset-x-0 z-20 mx-auto max-w-xs rounded-lg bg-typography-main
                   px-3 py-2 text-sm text-canvas-primary shadow-lg {showBelow ? 'top-full' : 'bottom-full'}"
        >{scoringTips[catName]}</span>
    </h3>
    <p class="text-center text-typography-grey text-sm">
        {#if isFetching}
            <Spinner size={"s"} thickness={"s"} isBlock={false}/>
        {:else}
            {score}
        {/if}/10
    </p>

    <form>
        <div class="flex flex-row-reverse items-center mx-auto justify-between w-full">
            {#each localOptions as { key, label }}
                <input id="{cat}-star-{label}"
                       class="hidden peer"
                       type="radio"
                       bind:group={score}
                       value={key}
                       name="score"
                       onclick={() => {
                           submit(key)
                       }}/>
                <label
                        class="min-w-0 flex-1 text-center text-[min(6vw,1.5rem)]
                               {shouldRotate}
                               cursor-pointer
                               before:content-['☆']
                               peer-checked:before:content-['⭐']"
                        for="{cat}-star-{label}"></label>
            {/each}
        </div>
    </form>
</div>
