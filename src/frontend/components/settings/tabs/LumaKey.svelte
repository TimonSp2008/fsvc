<script lang="ts">
    import { onMount } from "svelte"
    import { get } from "svelte/store"
    import { OUTPUT } from "../../../../types/Channels"
    import { Main } from "../../../../types/IPC/Main"
    import { requestMain } from "../../../IPC/main"
    import { outputs } from "../../../stores"
    import { send } from "../../../utils/request"
    import { clone, keysToID, sortByName } from "../../helpers/array"
    import { getLumaKeyOutput, getLumaKeySourceId, setLumaKeyEnabled, toggleOutputs, updateLumaKeyOutput } from "../../helpers/output"
    import InputRow from "../../input/InputRow.svelte"
    import Title from "../../input/Title.svelte"
    import MaterialDropdown from "../../inputs/MaterialDropdown.svelte"
    import MaterialToggleSwitch from "../../inputs/MaterialToggleSwitch.svelte"
    import Output from "../../output/Output.svelte"

    let displays: any[] = []
    onMount(async () => {
        displays = (await requestMain(Main.GET_DISPLAYS)) || []
    })

    $: lumaOutput = getLumaKeyOutput($outputs)
    $: lumaSourceId = lumaOutput ? getLumaKeySourceId(lumaOutput, $outputs) : ""
    $: grayscale = lumaOutput ? lumaOutput.lumaKeyGrayscale !== false : true
    $: sourceOutput = $outputs[lumaSourceId]

    $: sourceOptions = sortByName(keysToID($outputs))
        .filter((a) => !a.lumaKey && !a.stageOutput)
        .map((a) => ({ label: a.name || a.id, value: a.id }))

    $: screenOptions = displays.map((display, index) => ({
        label: `${display.label || `${index + 1}`} (${Math.round(display.bounds?.width || 0)}x${Math.round(display.bounds?.height || 0)})`,
        value: String(display.id)
    }))

    function toggle(enabled: boolean) {
        if (!enabled) {
            setLumaKeyEnabled(false)
            return
        }

        setLumaKeyEnabled(true, lumaSourceId)

        // put the new mask on a display of its own so it does not cover the presentation
        const created = getLumaKeyOutput()
        if (!created) return

        const currentOutputs = get(outputs)
        const sourceScreen = currentOutputs[getLumaKeySourceId(created, currentOutputs)]?.screen || ""
        const freeDisplay = displays.find((a) => String(a.id) !== sourceScreen)
        if (!freeDisplay) return

        changeScreen(String(freeDisplay.id), created.id)
    }

    function changeSource(sourceId: string) {
        updateLumaKeyOutput("lumaKeySource", sourceId)
    }

    function toggleGrayscale(value: boolean) {
        updateLumaKeyOutput("lumaKeyGrayscale", value)
    }

    function changeScreen(screenId: string, outputId = lumaOutput?.id || "") {
        const display = displays.find((a) => String(a.id) === screenId)
        const id = outputId
        if (!display || !id) return

        outputs.update((a) => {
            if (!a[id]) return a
            a[id].bounds = clone(display.bounds)
            a[id].screen = screenId
            return a
        })
        setTimeout(() => {
            const out = clone($outputs[id])
            send(OUTPUT, ["UPDATE_BOUNDS"], { id, ...out })
            toggleOutputs([id], { state: true })
        }, 100)
    }
</script>

<Title label="Luma Key Output" icon="hdmi" />

<MaterialToggleSwitch label="Enable Luma Key Output" checked={lumaOutput?.enabled === true} on:change={(e) => toggle(e.detail)} />

{#if lumaOutput?.enabled}
    <InputRow>
        <MaterialDropdown label="Source output" value={lumaSourceId} options={sourceOptions} on:change={(e) => changeSource(e.detail)} />
        <MaterialDropdown label="Display" value={lumaOutput.screen || ""} options={screenOptions} on:change={(e) => changeScreen(e.detail)} />
    </InputRow>

    <MaterialToggleSwitch label="Enable Grayscale Transparency" checked={grayscale} on:change={(e) => toggleGrayscale(e.detail)} />

    <div class="preview">
        <Output outputId={lumaOutput.id} outOverride={sourceOutput?.out || null} styleIdOverride={sourceOutput?.style || ""} lumaKey lumaGrayscale={grayscale} mirror />
    </div>

    <div class="hint">
        {grayscale
            ? "Transparent elements are kept as gray values, so soft edges and opacity stay intact."
            : "Every visible pixel is pure white and every transparent pixel pure black."}
    </div>
{/if}

<style>
    .preview {
        position: relative;
        width: 100%;
        aspect-ratio: 16 / 9;
        margin-top: 10px;
        overflow: hidden;
        background-color: black;
        border: 1px solid var(--primary-lighter);
        border-radius: 4px;
    }

    .hint {
        padding: 10px 0;
        font-size: 0.8em;
        opacity: 0.5;
    }
</style>
