<script lang="ts">
  import * as OSM from "osm-api";
  import { onMount } from "svelte";
  import { LocalStorageWrapper } from "abstreet-svelte-utils";
  import {
    loggedInUser,
    useCase,
    mode,
    type UseCase,
    ROUTE_NETWORK_ONLY_MODE_KINDS,
    DEFAULT_AUDIT_MODE,
  } from "../";

  const useCaseOptions: { value: UseCase; label: string }[] = [
    { value: "audit", label: "Audit and map sidewalks" },
    { value: "route-networks", label: "Generate and export route networks" },
  ];

  onMount(handleLogin);

  async function handleLogin() {
    if (OSM.isLoggedIn()) {
      let user = await OSM.getUser("me");
      $loggedInUser = {
        name: user.display_name,
        uid: user.id,
        avatarUrl: user.img?.href || "",
      };
    }
  }

  async function login() {
    try {
      await OSM.login({
        mode: "popup",
        clientId: "vyCV0t-IiskqNBgpiHvuSAmf2nC8K-zfByeFL6XtAzc",
        redirectUrl: `${window.location.origin}/speedwalk/land.html`,
        scopes: ["read_prefs", "write_api"],
      });
      await handleLogin();
    } catch (err) {
      window.alert(`Login failed: ${err}`);
    }
  }

  async function logout() {
    $loggedInUser = undefined;
    await OSM.logout();
  }
</script>

{#if $loggedInUser}
  <div class="nav-item dropdown">
    <button
      class="btn btn-outline-secondary dropdown-toggle"
      data-bs-toggle="dropdown"
      aria-expanded="false"
    >
      {#if $loggedInUser.avatarUrl}
        <img src={$loggedInUser.avatarUrl} alt="OSM avatar" height="30" />
      {/if}
      {$loggedInUser.name}
    </button>
    <ul class="dropdown-menu">
      <li>
        <h6 class="dropdown-header">
          <LocalStorageWrapper>
            <span>Speedwalk mode</span>
          </LocalStorageWrapper>
        </h6>
        {#each useCaseOptions as opt}
          <button
            class="dropdown-item"
            type="button"
            class:active={$useCase === opt.value}
            onclick={() => {
              useCase.set(opt.value);
              if (
                opt.value === "audit" &&
                ROUTE_NETWORK_ONLY_MODE_KINDS.includes($mode.kind)
              ) {
                mode.set(DEFAULT_AUDIT_MODE);
              }
            }}
          >
            {opt.label}
          </button>
        {/each}
      </li>
      <li><hr class="dropdown-divider" /></li>
      <li>
        <!-- svelte-ignore a11y_invalid_attribute -->
        <a class="dropdown-item" href="#" onclick={logout}>Logout</a>
      </li>
    </ul>
  </div>
{:else}
  <button class="btn btn-primary" onclick={login}>Login to OSM</button>
{/if}
