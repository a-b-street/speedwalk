<script lang="ts">
  import WaysLayer from "./WaysLayer.svelte";
  import ProblemControls from "./ProblemControls.svelte";
  import ProblemLayer from "./ProblemLayer.svelte";
  import CollapsibleCard from "../common/CollapsibleCard.svelte";
  import Jumbotron from "../common/Jumbotron.svelte";
  import Edits from "./Edits.svelte";
  import {
    backend,
    mutationCounter,
    refreshLoadingScreen,
    debugMode,
  } from "../";
  import { colors, type NodeProps, type WayProps } from "./";
  import type { ExpressionSpecification } from "maplibre-gl";
  import { GeoJSON, CircleLayer, Control, Popup } from "svelte-maplibre";
  import { SplitComponent } from "abstreet-svelte-utils/top_bar_layout";
  import { emptyGeojson } from "abstreet-svelte-utils/map";
  import { Checkbox, Loading } from "abstreet-svelte-utils";
  import type {
    Feature,
    LineString,
    FeatureCollection,
    Geometry,
    Point,
  } from "geojson";
  import Metrics from "./Metrics.svelte";
  import WayDetails from "./WayDetails.svelte";
  import LegendList from "../common/LegendList.svelte";

  // Don't make these deeply reactive; it's extremely slow
  let nodes: FeatureCollection<Point, NodeProps> = $state.raw({
    type: "FeatureCollection",
    features: [],
  });
  let ways: FeatureCollection<LineString, WayProps> = $state.raw({
    type: "FeatureCollection",
    features: [],
  });
  let pinnedWay: Feature<LineString, WayProps> | null = $state(null);

  let showNodes = $state(false);
  let onlyModified = $state(false);
  let showMajorRoads = $state(true);
  let showMinorRoads = $state(true);
  let showServiceRoads = $state(true);

  let showKinds = $state(
    Object.fromEntries(Object.keys(colors).map((kind) => [kind, true])),
  );

  let showProblemDetails = $state(true);
  let drawProblemDetails = $state(
    emptyGeojson() as FeatureCollection<
      Geometry,
      { label: string; color: string }
    >,
  );
  let showRoadSides = $state(false);

  let loading = $state("");

  let drawProblems = $state(emptyGeojson());

  $effect(() => {
    // Re-run when this changes. Other values below aren't dependencies, because they're async.
    // We're forced to use then() syntax.
    $mutationCounter;

    loading = "Recalculating model";
    refreshLoadingScreen().then(() => {
      try {
        nodes = JSON.parse($backend!.getNodes());
        ways = JSON.parse($backend!.getWays());
      } finally {
        loading = "";
      }

      if (pinnedWay) {
        let findId = pinnedWay.id;
        pinnedWay = ways.features.find((f) => f.id == findId)!;
      }
    });
  });

  const majorRoadCondition = [
    "any",
    ["in", ["get", "kind"], ["literal", ["Sidewalk", "Crossing", "Other"]]],
    ["get", "is_severance"],
  ] as ExpressionSpecification;

  function filterWays(): ExpressionSpecification {
    let all = [];
    all.push([
      "any",
      ["all", majorRoadCondition, ["literal", showMajorRoads]],
      ["all", ["!", majorRoadCondition], ["literal", showMinorRoads]],
    ]);
    if (!showServiceRoads) {
      all.push(["!", ["get", "is_service"]]);
    }
    if (onlyModified) {
      all.push(["get", "modified"]);
    }
    all.push([
      "in",
      ["get", "kind"],
      [
        "literal",
        Object.entries(showKinds)
          .filter((pair) => pair[1])
          .map((pair) => pair[0]),
      ],
    ]);
    return ["all", ...all] as ExpressionSpecification;
  }
</script>

<Loading {loading} />

<SplitComponent>
  {#snippet left()}
    <Jumbotron
      title="Sidewalks"
      lead="Audit and fix sidewalk tagging in this region. Use the Problems list and the map to find and fix issues."
    />

    <Edits />

    <ProblemControls {nodes} {ways} bind:drawProblems />

    {#if pinnedWay}
      <WayDetails {pinnedWay} {drawProblemDetails} bind:showProblemDetails />
    {/if}
  {/snippet}

  {#snippet main()}
    <WaysLayer
      bind:pinnedWay
      bind:drawProblemDetails
      {showProblemDetails}
      {nodes}
      {ways}
      {showRoadSides}
      filterWays={filterWays()}
    />

    <ProblemLayer {drawProblems} {pinnedWay} />

    <GeoJSON data={nodes}>
      <CircleLayer
        beforeId="Road labels"
        manageHoverState
        paint={{
          "circle-radius": 7,
          "circle-color": [
            "case",
            ["any", ["get", "is_crossing"], ["get", "is_explicit_crossing_no"]],
            "yellow",
            ["get", "is_kerb"],
            "pink",
            "grey",
          ],
          "circle-opacity": [
            "case",
            [
              "any",
              ["get", "is_crossing"],
              ["get", "is_explicit_crossing_no"],
              ["get", "is_kerb"],
            ],
            onlyModified ? ["case", ["get", "modified"], 1.0, 0.5] : 1.0,
            0,
          ],
          "circle-stroke-color": ["case", ["has", "tags"], "black", "grey"],
          "circle-stroke-width": 1,
        }}
        layout={{
          visibility: showNodes ? "visible" : "none",
        }}
      >
        <Popup openOn="hover">
          {#snippet children({ data })}
            {@const props = data?.properties ?? {}}
            {@const problems = JSON.parse(props.problems)}

            <h4>Node {props.id}</h4>
            <p>Ways: {props.way_ids}</p>
            <table class="table table-bordered">
              <tbody>
                {#each Object.entries(JSON.parse(props.tags || "{}")) as [key, value]}
                  <tr>
                    <td>{key}</td>
                    <td>{value}</td>
                  </tr>
                {/each}
              </tbody>
            </table>

            {#if problems.length}
              <u>Problems:</u>

              {#each problems as problem}
                <p>{problem.note}</p>
              {/each}
            {/if}
          {/snippet}
        </Popup>
      </CircleLayer>
    </GeoJSON>

    <Control position="top-right">
      <CollapsibleCard>
        {#snippet header()}Layers{/snippet}
        {#snippet body()}
          <Metrics bind:showKinds>
            {#snippet extraControls()}
              <Checkbox bind:checked={showMajorRoads}>
                Show major roads
              </Checkbox>

              <Checkbox bind:checked={showMinorRoads}>
                Show minor roads
              </Checkbox>

              <Checkbox bind:checked={showServiceRoads}>
                Show service roads
              </Checkbox>

              <Checkbox bind:checked={showRoadSides}>
                Show each side with sidewalks ✅ or not ❌
              </Checkbox>
            {/snippet}
          </Metrics>

          <h6 class="mb-2 mt-3">Others</h6>
          <Checkbox bind:checked={$debugMode}>Debug mode</Checkbox>
          <Checkbox bind:checked={showNodes}>Nodes</Checkbox>
          {#if showNodes}
            <LegendList
              items={[
                { label: "Crossing", color: "yellow" },
                { label: "Kerb", color: "pink" },
              ]}
              swatchClass="circle"
            />
          {/if}
          <Checkbox bind:checked={onlyModified}>Only modified objects</Checkbox>
        {/snippet}
      </CollapsibleCard>
    </Control>
  {/snippet}
</SplitComponent>
