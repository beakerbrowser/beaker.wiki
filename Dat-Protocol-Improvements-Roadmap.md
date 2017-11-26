This doc includes a few items that we can't hit yet, but shouldn't let out of sight.

### Discovery-swarm port usage

Currently, each dat takes up one port to listen for discovery. It would probably be possible to bring that down to one port, without too much trouble, by updating the discovery-swarm module to track peersSeen for each discovery key.

### Better DHT

The Mainline DHT has a 5 minute refresh rate and isnt able to do hole-punch signaling, which pushes us to use a semi-centralized alternative. A new DHT would solve that.

### "Reject" messages

When external storage is used, the Dat networking code has to double-check the hash of any files read, because the file may have multiple versions in its history, and not all storage solutions keep the full history.

This means that every read has to incur a hash computation. It'd be better if peers could do the hash-compute on write (which they must do) and let the sender know the hash was wrong, on receive, via a "reject" message.

See: https://github.com/mafintosh/hypercore/issues/55