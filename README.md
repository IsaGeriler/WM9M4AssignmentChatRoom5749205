# Multithreaded TCP Chat Room

A C++20 chat room for Windows with a Winsock server and a Dear ImGui client. Users can talk in a shared room and keep several direct conversations open at once. I built both sides for the University of Warwick’s Games Engineering module (WM9M4).

![Alpha and Beta see the same direct conversation in separate windows alongside the shared room](https://github.com/user-attachments/assets/b1c122a3-9d7f-4021-bc2f-3323fe64ab22)

## Build and run locally

Use Visual Studio 2022 with **Desktop development with C++**, MSVC v143 and the Windows SDK. The repository includes [Dear ImGui](ChatRoomClient/imgui), its Win32 and DirectX 11 backends, [FMOD](ChatRoomClient/FMOD) and the [notification sounds](ChatRoomClient/Resources).

1. Open [WM9M4AssignmentChatRoom5749205.sln](WM9M4AssignmentChatRoom5749205.sln), select **Release | x64** and build the solution.
2. Copy `ChatRoomClient/fmod.dll` and the entire `ChatRoomClient/Resources` folder into the directory containing `ChatRoomClient.exe`. Launch the client from that directory so FMOD can find the relative audio paths.
3. Start `ChatRoomServer.exe`. Wait for the console to report that it is listening on TCP port `65432`.
4. Launch `ChatRoomClient.exe` once per user. Each instance connects to `127.0.0.1:65432` by default.

The server listens on all IPv4 interfaces. Use a trusted network for local testing. Login only checks username availability. The server logs message contents, including direct messages.

## Try it with three clients

1. **Join the room.** Log in as `Alpha`, `Beta` and `Delta`. Pick a non-empty name without spaces. The client reserves `/exit`, and the server rejects names already in use.
2. **Broadcast.** Send `Ready?` from Alpha’s main chat using **Enter** or **Send**. All three clients should see the message, including Alpha.
3. **Send a direct message.** Select Beta under **Active Users** and send `Meet in the lobby`. Only Alpha and Beta should see it. Your own name is hidden from the list to prevent self-messaging.
4. **Test a disconnect.** Keep Alpha’s chat with Beta open. From Beta’s main chat, send `/exit` or close the client window. Alpha and Delta should see Beta leave. Send another message from Alpha’s open conversation. The server should reply `[SERVER] Beta is not connected!`.

## How messages move through the system

The [server](ChatRoomServer/server.cpp) starts a worker thread for each accepted connection and maps active usernames to sockets. A mutex protects the shared client registry. After login, the [client](ChatRoomClient/main.cpp) receives messages on a separate thread so the interface can keep drawing while the socket waits for data.

For a direct message, the server adds the sender’s name and forwards a copy to both participants. The table follows a conversation started by Alpha.

| Action | Client sends | Server response | Recipients |
| --- | --- | --- | --- |
| Choose a username | `Alpha` | `UNIQUE` or `NOT_UNIQUE` | Connecting client |
| Broadcast | `Ready?` | `[BroadcastMessage] Alpha Ready?` | All connected users |
| Message Beta | `/dm Beta Meet in the lobby` | `[DirectMessage] Alpha Beta Meet in the lobby` | Alpha and Beta |
| Beta leaves | `/exit` | `[SERVER] Beta left the chat` | Remaining users |
| Message Beta after disconnect | `/dm Beta Still there?` | `[SERVER] Beta is not connected!` | Alpha only |

The client keeps a separate in-memory history for each conversation. [FMOD](ChatRoomClient/sound.h) plays distinct sounds for broadcasts, direct messages and server notifications.

## Screenshots

<details>
<summary>Login and username validation</summary>

![Login window with the Login button disabled for an empty username](https://github.com/user-attachments/assets/12f2f284-1c2d-4571-afde-89f478caa469)

![Server console and clients showing a successful login, a duplicate username and a name containing a space](https://github.com/user-attachments/assets/761f3def-b5a8-4e12-b74f-1419702ff898)

</details>

<details>
<summary>Broadcasts and direct messages</summary>

![Alpha’s view of the shared room with broadcasts from Bravo and Delta](https://github.com/user-attachments/assets/4bfcb0ef-8098-4283-a771-e298aebd782c)

![Alpha chatting directly with Bravo while the shared room stays open](https://github.com/user-attachments/assets/054128ca-1de0-4e80-9f02-d1c103fc731a)

</details>

<details>
<summary>Server log from a three-client test</summary>

![Console showing connections, broadcast delivery, direct message routing and disconnects](https://github.com/user-attachments/assets/a25d4201-617f-4a00-91b6-77aa28c7d1d5)

</details>

## Known limitations

- **Session history.** Usernames and chat history are temporary. There are no persistent accounts or offline messages.
- **TCP framing.** The receiver can get a partial message or several messages in one read. A length prefix and a receive buffer per connection would let the parser reconstruct complete messages reliably.
- **Audio.** Notification sounds can occasionally stop after a client disconnects. I’d move playback onto the main thread and queue sound events from the receiver.
