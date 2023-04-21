Re-Banner's logic can be split into two big sections:
  - Early connection phase injection
  - Post-connection


From my testing in TF2 and CS:GO, default client ConVar values will allow the fingerprinting logic to occur one way or another.
In an event that clients turn off server->client file queries, Re-Banner will still be able to at least place fingerprints in downloads.

However, if clients decide to modify several specific ConVar values, Re-Banner won't be able to do anything. This can be the case with custom game config files - some generator websites turn these features off.


***
# 1. Early connection phase injection

  Re-Banner hooks into early player connection phases, to be fully precise the phase at which the server sends it's ConVar values to the player.
  At that stage, Re-Banner attempts to recognize the connecting player. Re-Banner also adds it's fingerprint file to the Download Table of the server, which essentially forces all clients to request it from the FastDownload server.

  From here, there are two options:
  
  1. The player is recognized through SteamID or IP.
     
     In this case, Re-Banner grabs the matching fingerprint from it's internal database and associates any yet unknown data (for example, a new SteamID joined from a known IP address or a known SteamID joined from a new IP address) to the matching fingerprint.


  2. The player is not recognized through neither SteamID or IP.

     In this case, Re-Banner generates a new unique fingerprint value but does NOT yet associate it with the client.


  After one of the two, Re-Banner will modify the value of **sv_downloadurl** like this

  **http://fastdownload.com/tf/serve.php?id=FINGERPRINT&url=**

  and send this value to the client. After it is sent, the ConVar is reverted back to it's original unmodified value.

  
  After this stage, the client starts downloading server content from the FastDownload URL that they received. serve.php is designed to respond with files that actually exist on the FastDownload server.

  During Re-Banner setup, you modified the serve.php file to store the path of the fingerprint file. Since Re-Banner adds it's fingerprint file to the Download Table, all connecting clients will eventually request that file as well. When that happens, serve.php checks whether the requested path is actually the fingerprint file path, and if so, dynamically generates that file on the FastDownloads server and sends it to the client, putting the value of the **id** GET parameter inside it.

  Due to how the Source Engine is designed, if the client already has the fingerprint file locally, the file they download from the FastDownloads server will not overwrite the file on disk. That way, even if we fail to recognize the player through SteamID and IP address, their local fingerprint file will be untouched and Re-Banner will be able to read it's true value in the 2nd stage.
  
***
# 2. Post-connection
  When the player fully connects to the server, they are queued for fingerprint checks by Re-Banner. Due to Source Engine limitations, only one player can be processed at any given moment, so it might take some time (usually not more than a minute) before it's their turn.

  Re-Banner starts by sending the original sv_downloadurl value to the player to hide it's presence. Then it queries the player for their fingerprint file.
  From here, there are two possible outcomes:

  1. The client successfully responds with the fingerprint file.

     This is the ideal outcome and it should be the most common one (at least, with default TF2 and CS:GO client ConVars). Re-Banner grabs the fingerprint and compares it against it's internal records. If it's the same fingerprint that we sent in stage 1, then that means the player did not have the fingerprint file previously; Re-Banner records the new player and their SteamID/IP. However, if the client responded with a fingerprint that differs from the one we sent in stage 1, then they have already had the fingerprint before connecting. Any yet unknown information (for example, a new SteamID or IP address) is associated with the fingerprint. After that, Re-Banner checks whether the fingerprint that the client sent is marked as banned - if so, Re-Banner takes action and re-bans the player.

  2. The client fails to respond with the fingerprint.
     This is not ideal. This may happen when clients turn off file querying through a ConVar, or they simply don't have the file (didn't download through FastDownloads or some nefarious reasons). At this point Re-Banner will be unable to identify players if they change their IP and SteamID to something that Re-Banner has never seen before, but we still have a chance to try and send the fingerprint file to the client. We have two options here:
     
     1. The client is capable of late-downloading files through File Network - this is our chance of placing a fingerprint in their downloads.
        Re-Banner uses File Network to send fingerprints to the client - either an existing one or a new one generated in Step 1.
        Once the file is received by the player, Re-Banner checks whether their fingerprint is marked as banned - if so, takes action and re-bans the player.
    
     2. The client is incapable of late-downloading files through File Network. This is the worst outcome, in this scenario we abort the process and work on the next player in queue.