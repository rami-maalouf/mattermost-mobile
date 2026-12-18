# iPhone Duo review

These recordings use a local Mattermost Team Edition server, synthetic accounts and the same Release Room conversation. They show simulator behavior. Physical devices, VoiceOver and Android still need separate checks.

| Screen | Upstream [60908a6](https://github.com/mattermost/mattermost-mobile/commit/60908a610f5d35047e35994a89146b55e326d159) | Proposed [56935da](https://github.com/rami-maalouf/mattermost-mobile/commit/56935dac94be34e6c921edf5bbbd253227dbba44) |
| --- | --- | --- |
| Folded channel list | [Add under the camera](upmain/list.png) | [Add inside the safe area](prduo/list.png) and [menu open](prduo/add.png) |
| Open in landscape | [Conversation](upmain/wide.png) | [List and conversation](prduo/wide.png) |
| Open in portrait | [Conversation](upmain/portrait.png) | [Conversation](prduo/portrait.png) and [drawer](prduo/drawer.png) |
| Folded thread | [Follow under the camera](upmain/thread.png) | [Follow beside the title](prduo/replyidle.png) |
| Keyboard | [Reply field](upmain/focus.png) | [Expanded field](prduo/replyfocus.png) and [Files and media](prduo/sheet.png) |

![Add and Follow in the folded layout](headers.png)
![Channel list and conversation in landscape](landscape.png)

## Select a channel

[Search for Des](prduo/search.png), [choose Design](prduo/selected.png), then [return to Release Room from the list](prduo/direct.png). Both selections close the drawer. [Watch the recording](select-channel.mp4).

## Keep the two drafts separate

Start with [an unsent channel draft](prduo/channel-draft.png). Open a thread, check the [empty reply field](prduo/empty.png), then write a different reply. Follow that text through [folded](prduo/reply.png), [unfolded](prduo/thread-wide.png), [book](prduo/book.png), [laptop](prduo/laptop.png), [portrait](prduo/tall.png) and [refolded](prduo/refolded.png). The software keyboard dismisses on unfold. [Send the reply once](send-reply.mp4) and check the [unsent channel draft](prduo/remaining.png).

![One reply on the sender and both receivers](delivery.png)

The [initial count](before.json) had two replies to the target post and 18 top-level posts in Release Room. The [first read](after.json) and [later read](settled.json) both had three replies and 18 top-level posts. The exact message occurred once across the entire test workspace. The recipients were already in that thread on [iPhone 17](prphone/presend.png) and [iPad mini](prpad/presend.png).

## Keyboard and text size

[Upstream opening](upstream-reply.mp4) and [PR opening and attachment sheet](open-files.mp4) show the folded thread. Check the first few frames for overlap as well as the final position. A brief overlap occurred during development on initial focus and after dismissing the sheet.

[Change the system text size with the keyboard open](resize.mp4). Inspect [wrapping](prduo/large-rest.png) and [attachment options](prduo/large-sheet.png). Compare the thread on iPhone 17 in [Denim](prphone/theme-denim.png), [Sapphire](prphone/theme-sapphire.png), [Quartz](prphone/theme-quartz.png), [Indigo](prphone/theme-indigo.png) and [Onyx](prphone/theme-onyx.png).

## Build and checks

Expo Simulators ran iPhone Duo on iOS 27.1 and iPhone 17 and iPad mini (A17 Pro) on 26.5. The original PNGs are in the device folders. Comparison images use matching crops. Video excerpts omit login and are trimmed and scaled. The GIF samples the portrait recording at 14 fps.

Each arm64 simulator build uses its own Release native binary and a fresh Hermes bundle. The two upstream commits since the original native builds changed no native sources, manifests or dependency locks. Local simulator signing settings and Pods are outside the PR. Compare [build hashes](builds.txt) and [file checksums](SHA256SUMS).

Jest ran 777 suites successfully, with two skipped. It passed 11,153 tests and all 320 snapshots, with six tests skipped. TypeScript and lint passed. This run used simulator controls for the device scenarios. It did not run the hosted Detox or Maestro jobs.
