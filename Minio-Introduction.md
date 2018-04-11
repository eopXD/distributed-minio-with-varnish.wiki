# Minio Understanding
## Diagram of object layer
![](https://images.contentful.com/le3mxztn6yoo/38fEm2fQRaMy88M6mIkM0Y/755670b7ffb4af158f91f3bd92893b12/minio.png)


## mc (upload&download&healing)
Add minio server into as host, naming it  ntu

`$  mc config host add ntu http://<IP_ADDRESS> <ACCESS_KEY> <SECRET_KEY>`

Create bucket

`$  mc mb ntu/ck20jimmy`

Listing

`$  mc ls ntu`
`[2018-02-02 17:19:10 PHT]     0B ck20jimmy/`

Upload

`$  mc cp <LOCAL_FILE> ntu/ck20jimmy`

Download

`$  mc cp ntu/ck20jimmy/<FILE_NAME> <LOCAL_DIRECTORY>`

How things work behind…

* [Reed-Solomon codes](https://www.cs.cmu.edu/~guyb/realworld/reedsolomon/reed_solomon_codes.html) for erasure coding
* [Explanation](https://www.youtube.com/watch?v=jgO09opx56o&feature=youtu.be) by BackBlaze
* [BLAKE2 hashing](https://blog.minio.io/accelerating-blake2b-by-4x-using-simd-in-go-assembly-33ef16c8a56b)  for bit rot protection

By default minio server will make half of the drives as **parity drives**

We may **reduce** parity drive number to save more space.

**Parity drive number = can withstand drive failure(s)**

| Total Drives (N)  | Data Drives (D) | Parity Drives (P) | Storage Usage Ratio |
| ----------------- | --------------- | ----------------- | ------------------- |
| 12 | 6 | 6 | 2.00 |
| 12 | 7 | 5 | 1.76 |
| 12 | 8 | 4 | 1.53 |
| 12 | 9 | 3 | 1.38 |
| 12 | 10 | 2 | 1.24 |

Minio x3 (each 4 folder)
### Q: Data where? Parity where?
y4m4 [3:40 PM]

`that changes per object @eopXD`

eopXD [3:42 PM]  
`can you explain it further, so all the drives would be part of the data and part of the parity?`

y4m4 [3:43 PM]  
`yes @eopXD in minio erasure coding is at object level  
i.e each object name decides which disks will have data and parity will be based on a rotating distribution. (edited)  
Distribution: hashOrder(object, dataBlocks+parityBlocks), ( at xl-v1-metadata.go )  
basically like this  
this returns an array of indices which is used to write the shards in the required order.`

in `xl.json` of the file folder…

`"distribution":[10,11,12,1,2,3,4,5,6,7,8,9]`

[ ] Figure out how is file distributed with the sequence.

### Q: How is block size determined?

`
// NewErasureStorage creates a new ErasureStorage. The storage erasure codes and protects all data written to the disks.
`

```go
func NewErasureStorage(disks []StorageAPI, dataBlocks, parityBlocks int
      , blockSize int64) (s ErasureStorage, err error) {
      shardsize := (int(blockSize) + dataBlocks - 1) / dataBlocks
      erasure, err := reedsolomon.New(dataBlocks, parityBlocks,
        reedsolomon.WithAutoGoroutines(shardsize))
```

### Q: What Happens during PUT?

### Q: What Happens during GET?

```go
func (xl xlObjects) getObject(bucket, object string, startOffset int64
      , length int64, writer io.Writer, etag string) error {
```

https://github.com/minio/minio/tree/master/docs/backend/xl

