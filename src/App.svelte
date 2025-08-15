<script lang="ts">
  import chatText from './assets/22.07.2024.txt?raw'

  let allowedUsers = $state(["energia", "Papusica", "Vulpita", "fire_fly", "GRINCH", "Grimm", "AZ", "seraph", "MVC", "suparel"])
  // svelte-ignore state_referenced_locally
  const allImportantUsers = [...allowedUsers]
  let chatLines = chatText.split("\n").filter(Boolean)
  let filterActive = $state(true)
  let replies = $derived(chatLines.filter(isVisible))

  function toggleFilter() {
    filterActive = !filterActive
  }

  function filterUsers(users: string[]) {
    allowedUsers = [...users]
  }

  function isVisible(line: string) {
    if (!filterActive) return true

    const match = line.match(/<([^>]+)>/)

    if (!match) return false

    return allowedUsers.includes(match[1])
  }

  function parseLine(line: string) {
    const match = line.match(/^(\w+\s+\d+\s+\d{2}:\d{2}:\d{2}) <([^>]+)>\s*(.*)$/);
    let timestamp, user, message;

    if (match) {
      timestamp = match[1];
      user = match[2];
      message = match[3];
    }

    return {
      timestamp: timestamp || '',
      user: user || '',
      message: message || ''
    }
  }

  type SnippetLineProps = {
    timestamp: string
    user: string
    message: string
  };
</script>

<div class="pannel">
  <button onclick={toggleFilter}>
    {filterActive ? "Arata intreaga discutie" : "Arata replicile relevante"}
  </button>
  <button onclick={() => {
    filterUsers(allowedUsers.length !== 1 ? ['energia'] : allImportantUsers)
  }}>
    {allowedUsers.length === 1 ? "Arata utilizatorii relevanti" : "Arata doar energia"}
  </button>
</div>

<div class="custom-filter">
  <div>Filtreaza manual</div>
  <input type="text" bind:value={allowedUsers} />
  <div>Replici afisate: {replies.length}</div>
</div>

{#snippet row({ timestamp, user, message }: SnippetLineProps)}
  <div class="timestamp">{timestamp}</div>
  <div class="user" style={user === 'energia' ? 'color: red;' : ''}>{user}</div>
  <div class="message">{message}</div>
{/snippet}

<div class="display">
  {#each replies as reply}
    {@render row(parseLine(reply))}
  {/each}
</div>

<style lang="scss">
  .pannel {
    position: absolute;
    top: 1rem;
    right: 1rem;
  }
  .custom-filter {
    position: absolute;
    top: 1rem;
    left: 1rem;
    display: flex;
    align-items: center;
    gap: 10px;

    input[type=text] {
      padding: 0.5rem;
    }
  }
  .display {
    margin-top: 3rem;
    display: grid;
    grid-template-rows: auto;
    grid-template-columns: min-content min-content 1fr;
    gap: 5px 10px;
    font-family: sans-serif;

    .timestamp {
      &::before {
        content: "[";
      }
      &::after {
        content: "]";
      }

      min-width: max-content;
      color: gray;
      font-style: italic;
    }

    .user {
      &::before {
        content: "<";
        color: gray;
      }
      &::after {
        content: ">";
        color: gray;
      }

      font-weight: bold;
      text-align: start;
    }

    .message {
      text-align: start;
    }
  }
</style>