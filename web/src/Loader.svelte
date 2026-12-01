<script lang="ts">
  import { PolygonToolLayer } from "maplibre-draw-polygon";
  import { SplitComponent } from "abstreet-svelte-utils/top_bar_layout";
  import { bbox } from "abstreet-svelte-utils/map";
  import { Loading } from "abstreet-svelte-utils";
  import { OsmLoader } from "abstreet-svelte-utils/osm";
  import * as backendPkg from "../../backend/pkg";
  import { backend, refreshLoadingScreen, map } from "./";
  import type { Feature, Polygon } from "geojson";
  import LoadRelationInput from "./common/LoadRelationInput.svelte";

  let loading = $state("");

  async function onload(
    osmInput: Uint8Array,
    boundary: Feature<Polygon> | null,
  ) {
    try {
      loading = "Importing OSM data";
      await refreshLoadingScreen();
      $backend = new backendPkg.Speedwalk(osmInput, boundary);
      zoomFit();
    } catch (err) {
      window.alert(`Bad OSM input: ${err}`);
    } finally {
      loading = "";
    }
  }

  function zoomFit() {
    $map!.fitBounds(bbox(JSON.parse($backend!.getNodes())), {
      animate: false,
      padding: 10,
    });
  }
</script>

<Loading {loading} />

<SplitComponent>
  {#snippet left()}
    <OsmLoader
      map={$map!}
      onloading={(msg) => (loading = msg)}
      {onload}
      onerror={(msg) => {
        window.alert(msg);
        loading = "";
      }}
    >
      <LoadRelationInput onSuccess={zoomFit} />
    </OsmLoader>
  {/snippet}

  {#snippet main()}
    <PolygonToolLayer />
  {/snippet}
</SplitComponent>
