# LPC 26

1. Two threads, one file. Nobody violates a lock order, because only one of the two blocking objects is a lock. I will describe it more in later slide's diagram.

2. Lockdep sees only ni_lock; the other half of the cycle is a page flag with no lockdep annotation. Tetsuo’s summary in the thread: "Since no lockdep annotation is used for example, PG_locked bit, this deadlock cannot be detected by lockdep"

Context A cannot reach [E] unlock(ni_lock) until Context B performs [E] folio_unlock; Context B cannot reach [E] folio_unlock because it is blocked at [W] lock(ni_lock).

The fix that landed with the changing the code `ni_lock()`

3. Reported by Gavin, found with an internal syzkaller reproducer and a bpftrace script. Andrew Morton asked on-list whether DEPT would have caught it. I will describe it more in later slide.

4. The window is opened deliberately: hugetlb_wp() must drop the fault mutex and the VMA lock before unmap_ref_private(), but it keeps the pagecache folio locked across that window. Lockdep cannot help, since A is a folio lock.

Context A cannot reach [E] folio_unlock because it is blocked at [W] lock(fault_mutex) (the re-take after unmap_ref_private()); Context B cannot reach [E] unlock(fault_mutex) because it is blocked at [W] folio_lock. Same shape as the ntfs3 cycle, with the two roles swapped.

The fix that The folio lock is now taken only for the CoW case.