#### 1. Core Use Cases:

```
a. upload image(s)
b. view images(s).

Important aspects of the system are:

* There is no limit to the number of images that will be stored, so storage scalability,     
  in terms of image count needs to be considered.
* There needs to be low latency for image downloads/requests.
* If a user uploads an image, the image should always be there (data reliability for images).
* The system should be easy to maintain (manageability).
* Since image hosting doesn't have high profit margins, the system needs to be cost-effective
```

#### 2. Design goals:
```
a. Low latency (fast retrieval)
b. highly available.
c. Consistency.
d. Cost effective.
```

#### 3. Dive Deep:

```
* Download Speed: Upload Speed => 3:1
* Read will be mostly from cache and writes will have to be written to DB(SSDs) eventually,    
  DB writes will be slower than the reads.
* It makes sense to have different services for reads and writes.
```