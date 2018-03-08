![](https://www.thomas-krenn.com/de/wikiDE/images/thumb/e/e0/Linux-storage-stack-diagram_v4.10.png/400px-Linux-storage-stack-diagram_v4.10.png)

1) Application processes: open devices and perform read/write syscalls from user space

int fd = open(filename, flags)
do_sys_open(filename, …)
getname(filename) // copy filename from user space
strncpy_from_user()
int fd = get_unused_fd_flags() // returns first unused file descriptor
struct files_struct *files = current->files
struct file *f = filp_open(filename)
open_namei
dentry = cached_lookup or real_lookup // lookup operation for filesystem
dentry_open // initializes file struct
fd_install
current->files->fd[fd] = file
read(fd, buf, sizeof(buf))
struct file *file = fget(fd)
file->f_op->read
2) Virtual File System: directs syscalls to block based File Systems. Four primary objects:

superblock: represents mounted filesystem,
inode (index node): represents a file (file metadata), one per file.
kdev_t i_rdev: real device node, has M/m number to identify special file
struct inode_operations *i_op: filesystem’s implemented functions that VFS can invoke on an inode: mkdir, link, …
dentry: represents directory entry, not stored on disk
file: opened file associated with process that opened it
struct file_operations *f_op: read, write, seek, mmap, open, ioctl, etc
3) File systems:  Added to kernel via module or statically linked

init_module -> register_file_system
Creates bio and configures it. A bio represents an I/O operation.  A bio uses an array bio_vec (array defined by bi_io_vec and bi_idx). A bio_vec defines a tuples <page, offset, length> that describes a segment in the I/O operation. Methods:

bio = bio_alloc -> mempool_alloc -> from memory pool of bios
set bio‘s parameters:
bi_bdev: block device descriptor
bi_io_vec: addrs of bio_vec‘s array, each describes segment in I/O operation (page, length, offset)
bi_cnt: number of bio_vec in bi_io_vec array
bi_rw: flag to indicate read or write
bi_end_io: callback function for completed operation. Points to complete_request -> complete, which wakes up task submitting bio (sync request)
submit_bio -> generic_make_request(bio)
q = bdev_get_queue(bio->bi_bdev)
q->make_request_fn -> dm_request
wait_for_completion: sleeps until operation completed
4) Page Cache: checks if pages requested are cached

Block layer: 

Block device structs

struct gendisk defines block device:
int major, int minors, char disk_name[], struct block_device_operations *fops, struct request_queue *queue
struct request: populates request_queue
struct request_queue *q: container queue of the request
sector_t sector: sector for data access
unsigned long nr_sectors:
struct bio *bio
char *buffer: buffer for data transfer
struct request *next_rq
struct block_device_operations: similar to file_operations
open, release, ioctl
media_change, revalidate_disk
struct bio
Block device initialization:

register block device: register_blkdev(major, name)
initialize request queue: myqueue = blk_init_queue(myrequest, mylock)
allocate gen disk: mydisk = alloc_disk(1)
initialize gendisk: mydisk->fops = &myblockops; …
add disk to block subsystem: add_disk(&mydisk)
Block device request method: my_request(struct request_queue *rq)

get all requests in queue: while (req = elv_next_request(rq))
5) Device Mapper: virtual block device driver that maps physical block device (target device) to virtual block device (DM itself). Targets can be crypt, raid, multipath, etc Operations:

Clone BIO: clones the BIO, and changes the clone’s completion handler to clone_endio(). clone is needed because target device might change clone’s fields.
Map clone: clone is passed to target driver, which modifies bio’s fields such as bi_bdev field to route clone
Submit clone to routed device
Completion: DM’s completion handler calls the target’s completion handler, which remaps or completes BIO
Uses pass-through request queue:

queue = blk_alloc_queue()
q->make_request_fn = dm_request
dm_request:

clone_bio
map_bio
clone->bi_end_io = clone_endio
map(clone) -> multipath_map
generic_make_request(clone) -> q->make_request_fn -> blk_queue_bio
clone_endio

target->end_io -> multipath_end_io
if incomplete: return (target will handle io)
if requeue or no error: dec_pending
dec_pending
if requeue: queue_bio: add to list of deferred IO md->deferred, and queue_work(md->wq) -> dm_wq_work -> generic_make_request
complete IO: bio_endio-> bio->bi_end_bio
6a) dm-multipath: supports the mapping of multipathed devices, through usage of their path groups. Improves performance and reliability by adding load balancing, traffic shaping, etc. It determines which device to route BIO using round-robin path selection modules struct target_type multipath_target:

map = multipath_map -> select_path (in round robin path selector module)
end_io = multipath_end_io -> return 0 or error, fail_path, call end_io for the other path
if complete return 0, else return error or fail_path
6b) Multi Device driver

md driver

md_init
register_blkdev
blk_register_region
md_probe
md_alloc
blk_alloc_queue
blk_queue_make_request(md_make_request)
alloc_disk
add_disk
md_make_request
mddev->pers->make_request(mddev, bio)
RAID0 driver

raid0_init
register_md_personality(raid0_personality)
struct md_personality raid0_personality:
make_request = raid0_make_request
raid0_make_request
struct bio *split
while (split != bio)
split = bio_split(bio, sectors)
bio_chain(split, bio): split->bi_end_io = bio_chain_endio = bio_endio
split->bi_bdev = map_sector()
generic_make_request(split)
7) Block layer generic_make_request: collects BIOs from filesystem (or from virtual block device) into requests and merges requests (plugging) to enhance performance, and passes requests to block device.

generic_make_request(bio) -> q->make_request_fn -> blk_queue_bio(q, bio)
elv_merge -> return ioscheduler.ops.elevator_merge_fn -> returns 1 of 3:
if NO_MERGE -> insert bio to new request
get_request, if failed bio_endio
init_request_from_bio
add_request
if plugged (first req in queue) -> list_add_tail
if unplugged
add_act_request -> ioscheduler.ops.elevator_add_req_fn
blk_run_queue -> q->request_fn -> scsi_request_fn
if FRONT_MERGE/BACK_MERGE
bio_attempt_back/front_merge: merge bio into biolist (tail/head) of request
req->biotail->bi_next = bio
attempt_back/from_merge -> attempt_merge -> elv_merge_requests -> elevator_merge_req_fn
if req merged: elevator_merged_fn -> IO scheduler might reposition req if needed (noop doesn’t, cfq does)
8) I/O scheduler: employed for scheduling and reordering of I/O operations

struct elevator_ops
elevator_merge_fn: checks if new request can be merged with existing request, and returns position for merging (back or front)
elevator_merge_req_fn: merges two requests into one.
elevator_merged_fn: called after merging requests. Scheduler might reposition request.
elevator_add_req_fn: add request to request queue.
elevator_dispatch_fn: select request to dispatch next.
elevator_init_fn: malloc and initialize queue(s)
use of elevator ops:
blk_queue_bio:
elevator_merge_fn: to see how to merge
elevator_merge_req_fn (merges reqs) and elevator_merged_fn (reposition reqs)
get_request (new request), elevator_add_req_fn
blk_run_queue
q->request_fn -> blk_peek_request(q) -> elevator_dispatch_fn
Types of elevator:

Linus elevator: inserts req (back or in order) or merges req (back/front merge)
if req exists adjacent to sector -> merge requests (back merge usually, front merge rare)
if very old req in queue -> new req to tail -> prevent starvation
otherwise insert req in order
Deadline scheduler:
Req starvation: Linux elevator can cause starvation to IO operations on different part of disk
Read starvation: Write asynchr (process doesn’t block), reads sychr (process blocks on them) -> read latency affects performance much more than write latency
Minimize starvation -> each request gets expiration time (500ms read, 5 sec write) -> request deadline
3 queues: ordered, read FIFO, write FIFO
service ordered queue unless read/write queue expires
Anticipatory scheduler: to improve global throughoutput
3 queues like deadline scheduler
after a read request, it anticipates another read request, so it doesn’t move disk head from current position immediately. Instead of moving to next request from an unrelated process, it opens a small window (6ms) for the same process to submit a new request.
keeps track of per-process statistics to anticipate requests
CFQ (complete fairness queuing) scheduler:
several queues running simultaneously, all requests from a process go to the same queue. Each queue gets a time slice from a round robin algorithm -> fairness at process level
R-B trees for sorting, hashing for back merges.
Noop (no operation) scheduler:
merges all requests to FIFO without reordering.
for random-access block devices -> seeking causes no overhead
SCSI stack

9) SCSI Disk driver (sd.c, SD driver, SCSI upper layer)

Structures:

struct scsi_driver: gendrv (probe, remove, …), rescan, done, eh_action
struct scsi_disk: scsi_driver, scsi_device, gendisk
Methods

module_init(init_sd())
register_blkdev(major)
scsi_register_driver(sd_template.gendrv): probe = sd_probe, done = sd_done, …
sd_probe: called when new scsi disk found. sets mapping between hctl and /dev/sdx. A scsi device scsi_device has already been allocated, with a request queue. sd_probe will change its prep_fn for a scsi disk prep_fn
alloc and init struct gendisk *gd = alloc_disk -> alloc_disk_node -> init_part_stats
gd = alloc_disk -> alloc_disk_node -> init_part_stats
gd->major, minor, queue, fops = sd_ops
alloc and init a scsi_disk: struct scsi_disk *sdkp
sdkp = kzalloc
blk_queue_prep_rq(sdp->request_queue, sd_prep_fn): changes q->prep_rq_fn from scsi_prep_fn to sd_prep_fn
 gd = sdkp->disk;
add_disk(gd);
sd_prep_fn: builds scsi command from request
struct gendisk *disk = rq->rq_disk;
struct scsi_disk *sdkp = scsi_disk(disk);
struct scsi_cmnd *SCpnt = rq->special
SCpnt->cmnd = mempool_alloc(sd_cdb_pool, GFP_ATOMIC);
SCpnt->cmnd[0] = WRITE/READ…
block to LBA, length
10) SCSI mid-layer (scsi_lib.c): library of functions that glue SCSI upper layer and low layer

scsi_probe_and_add_lun
struct scsi_device *sdev = scsi_device_lookup_by_target(struct Scsi_Host, lun);
sdev = scsi_alloc_sdev(starget, lun, hostdata);
sdev->request_queue = scsi_alloc_queue(sdev);
blk_queue_prep_rq(q, scsi_prep_fn);
blk_queue_softirq_done(q, scsi_softirq_done);
blk_queue_rq_timed_out(q, scsi_times_out);
blk_queue_lld_busy(q, scsi_lld_busy);
after scsi device is allocated and initialized, it ‘must’ call sd_probe to initialize scsi disk if device is a disk. It will replace scsi_prep_fn
scsi_request_fn
 forever (breaks when req==NULL)
req = blk_peek_request(q)
while (elv_next_request -> elevator_dispatch_fn)
q->prep_rq_fn -> sd_prep_fn: creates scatter-gather list of bio vectors, and scsi command
cmd->scsi_done = scsi_done: call back function for LLD to call when cmd completes
rtn = scsi_dispatch_cmd(cmd): dispatch command to low-level driver
host->queuecommand(host, cmd)
if rtn == HOST_BUSY or TARGET_BUSY
scsi_queue_insert(cmd): requeue command (before other cmds in queue) -> blk_requeue_request -> elv_requeue_request
blk_delay_queue
scsi_done -> blk_complete_request -> raiseblk_irq -> q->soft_irq_done
scsi_softirq_done
disposition = scsi_decide_disposition -> checks host bytes, msg bytes, check condition, no retries
case SUCCESS/FAIL: scsi_finish_command -> scsi_io_completion
all bytes finished: scsi_end_request
fail: scsi_end_request
no error but bytes not finished: scsi_requeue_cmd -> unprep command and blk_requeue_request
retry immediately: scsi_queue_insert(eh_retry)
retry delay: scsi_queue_insert(device_busy)
 case RETRY: scsi_queue_insert -> elv_requeue_request
Resolution from scsi_softirq_done:

back to DM layer (success or fail):
scsi_end_request -> blk_finish_request -> req->end_io -> clone_endio
retry request at midlayer (host busy, queue full, not all bytes completed). Retry same command immediately. Requeues command, which goes before all other commands in the queue.
scsi_queue_insert 
blk_requeue_request -> elv_requeue_request
queue_work(device->requeue_work)
requeue request at SD layer (no errors but bytes not finished). New command is preped and issued.
scsi_requeue_cmd
blk_unprep_request, scsi_put_command -> free memory
blk_requeue_request
scsi_run_queue
11) SCSI Host Adapter (SCSI low layer Low Level Driver): Structures

struct scsi_host_template: only one instance per driver
queuecommand: used by SCSI layer to send scsi cmd to LLD. Can return 0 (cmd accepted), device_busy (block device temporarily) or host_busy (block all devices on host temporarily). Call done() callback when cmd completed.
target_alloc
slave_alloc
Scsi_Host: each instance of a host adapter gets one (if there are two SAS HBA cards, there will be two Scsi_Host)
Scsi_Device: one per SCSI device on bus.
Scsi_Cmnd: represents one SCSI command
Scsi_Host, target, lun, channel, cmnd, scsi_done, Scsi_Pointer, result
Methods

probe(pci_dev pdev, pci_device_id)
ioc = pci_get_drvdata(pdev)
Scsi_Host = scsi_host_alloc(scsi_host_template)
scsi_add_host(Scsi_Host)
scsi_scan_host
queuecommand

from https://jlmedina123.wordpress.com/2015/03/19/linux-io-stack-summarized/