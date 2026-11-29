# librqbit 9.1.0, patched for Storm

This is librqbit 9.1.0 from crates.io (`webui/`, `examples/` and their manifest
entries removed), wired in through `[patch.crates-io]` in the workspace
`Cargo.toml`. Every change is marked `[Storm patch]` in the source.

## Configurable piece picking

Upstream always downloads files one at a time (sorted by name), each from its
first piece, then its last, then the rest in order (`// TODO: make it configurable`
in `torrent_state/live/mod.rs`).

- `src/piece_picking.rs` (new): `PiecePicking` (`RarestFirst`, the default, or
  `Sequential`), `FilePriority` (`Low` / `Normal` / `High`), `PickerSettings`, the
  compiled `FilePriorities` (file order and priority tiers) and `PieceAvailability`
  (how many live peers have each piece).
- `chunk_tracker.rs`: `iter_queued_pieces` became `pick_queued_piece`. In
  sequential mode it walks the files in priority-then-name order, as upstream did.
  In rarest-first mode it takes, within the highest tier that has a piece the peer
  can give us, the piece with the lowest availability (ties broken from a random
  offset).
- `piece_tracker.rs`: `AcquireRequest` gets `piece_availability`. Streaming
  priority pieces still come first, and stealing is unchanged.
- `torrent_state/live/peers/mod.rs`, `torrent_state/live/peer/mod.rs`, and
  `on_have` in `torrent_state/live/mod.rs`: keep `PeerStates::availability` in
  sync. A live peer's bitfield is added when it goes live and removed when it
  leaves. Bitfield updates and `have` messages adjust it too.
- `torrent_state/mod.rs`: `ManagedTorrentShared::picker` holds the settings, so
  they survive pause and resume. `ManagedTorrent::picker_settings()` and
  `set_picker_settings()` read and change them, and a change applies at once to a
  live torrent.
- `session.rs`: `AddTorrentOptions::picker` sets the initial settings.

## Piece map

`ManagedTorrent::have_pieces()` (`torrent_state/mod.rs`) returns the have-bitfield,
for Storm's piece map.

librqbit doesn't persist the piece picking settings. Storm stores them in its own database
(`storm-engine/src/db.rs`, table `picking`) and reapplies them at startup.

## Finished files are reopened read-only

Upstream keeps every file open read/write for as long as the torrent is loaded.
On Windows that stops a downloaded `.exe` from starting ("the file is in use by
another process"): Windows won't run an image another process has open for writing.
Upstream left this as a comment ("reopen it read only") in two places.

- `storage/mod.rs`: `TorrentStorage::on_file_completed(file_id)`, a default no-op,
  forwarded by `Box` and the middlewares (checked in `storage/test_util.rs`).
- `storage/filesystem/opened_file.rs`: `OpenedFile` tracks whether its handle is
  writable. `reopen_read_only()` swaps it for a read-only one. `lock_writable()`
  (which replaces `try_mark_sparse()`) reopens it read/write if anything writes again.
- `storage/filesystem/fs.rs`: writes go through `lock_writable()`. `ensure_file_length`
  does nothing if the length is already right, so it doesn't undo the read-only
  reopen on resume. `on_file_completed` calls `reopen_read_only()`.
- `torrent_state/live/mod.rs`: `on_piece_completed` reports each file whose last
  piece this was, after releasing the state lock.
- `torrent_state/initializing.rs`: after the check, reports the files that are
  already complete.

## Upgrading librqbit

Copy the new release over this folder and drop `webui/`, `examples/` and the
`[[example]]` entries again. Then re-apply the `[Storm patch]` hunks, using a diff
against the pristine 9.1.0 crate. Run the library tests with:

    cargo test --manifest-path vendor/librqbit/Cargo.toml --no-default-features --features rust-tls --lib

Delete `vendor/librqbit/Cargo.lock` and `target/` afterwards. The workspace lock
file is the one that counts.
