<script>
  let title = $state('');
  let message = $state('');
  let showCard = $state(false);

  async function notify() {
    let permission = Notification.permission;

    if (permission !== "granted") {
      permission = await Notification.requestPermission();
    }

    if (permission === "granted") {
      new Notification(title || "Neue Nachricht!", {
        body: message || "Du hast eine Benachrichtigung erhalten."
      });
    }

    showCard = true;
    setTimeout(() => showCard = false, 3000);
  }
</script>

<main>
    <div>
  <h1>Notification Übung</h1>

  <input type="text" bind:value={title} placeholder="Titel" />
  <br />
  <textarea bind:value={message} placeholder="Nachricht"></textarea>
  <br />
  <button onclick={notify}>Send</button>
    </div>
</main>


{#if showCard}
  <div class="card">
    <h2>{title || "Neue Nachricht!"}</h2>
    <p>{message || "Du hast eine Benachrichtigung erhalten."}</p>
  </div>
{/if}

<style>
    .card {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: pink; 
      padding: 12px 16px;
      border-radius: 8px;
      box-shadow: 0 2px 6px ;
      font-size: 14px;
    }

    div{
        display: flex;
        justify-content: center;
        align-items: center;
    }
  </style>
  