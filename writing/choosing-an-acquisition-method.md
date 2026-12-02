# Physical, Logical or Sparse? Choosing How to Acquire a 2 TB Drive

*Scenario: an examiner arrives at a scene with a 2 TB drive to collect, and no specific files have been named as relevant.*

When dealing with a 2 TB drive at a scene, the decision should not be made only by asking which acquisition method is the fastest. It also depends on how much evidence I am willing to risk leaving behind. In my understanding, accuracy in digital forensics is not limited to copying the files that are currently visible. It also means preserving information that may explain what happened before the drive was collected. That is why it is important to understand physical, logical and sparse acquisitions before selecting one.

## The three options

**Physical acquisition** creates a bit-by-bit copy of the entire drive. It collects the existing files along with partitions, file system information, slack space, unallocated space, and deleted data that may still be recoverable. NIST describes bit-stream imaging as copying the original media along with its free and slack space (Kent et al., 2006). The main disadvantage is that reading and copying a full 2 TB drive could take several hours and needs a destination drive with enough space. However, it gives the examiner the most complete version of the evidence.

**Logical acquisition** is more selective. It copies the files and folders currently available through the file system. It is useful when an investigator is asked to collect only certain documents, emails or pictures. But it may not include deleted files, unallocated space, or other information outside the active file system.

**Sparse acquisition** is a middle option. It collects selected files and may also include some fragments of deleted or unallocated data. This can reduce the time and storage needed while recovering more than a basic logical acquisition (Nelson et al., 2025).

Both logical and sparse acquisitions require the examiner to decide what is relevant before the full examination is done. In this scenario, that would be my main concern, because no specific files are identified. Selecting only part of the drive before knowing what happened could cause important evidence to be missed.

## What I would do

I would perform a **physical acquisition** using FTK Imager 4.7.1.

- **Write protection:** connect the original drive to a forensic laptop through a compatible Tableau hardware write blocker, so the laptop or its operating system cannot accidentally change the source drive.
- **Documentation first:** record the drive's model, serial number, condition, connection type, and the date and time of acquisition before starting.
- **Destination:** a wiped and documented 4 TB external SSD over a fast interface such as USB 3.2, saving the image in E01 format. I would choose 4 TB instead of another 2 TB drive so there is room for the image, the acquisition records and extra working space, without depending on compression.
- **Local first:** save the first image locally instead of directly to network storage, because an unstable connection at the scene could interrupt such a large transfer.
- **Verify:** use FTK Imager's verification feature to compare the hash values of the source and the image. These values help show that the evidence was copied without being changed (AccessData Group, Inc., 2021).
- **Second copy:** document any bad sectors or errors, then create a second verified copy on separate storage.

A logical or sparse acquisition would save time, but I believe a physical acquisition fits this situation better because it avoids making assumptions about which parts of the drive will become important later.

## References

AccessData Group, Inc. (2021). *FTK Imager user guide.* https://d1kpmuwb7gvu1i.cloudfront.net/Imager/4_7_1/FTKImager_UserGuide.pdf

Kent, K., Chevalier, S., Grance, T., & Dang, H. (2006). *Guide to integrating forensic techniques into incident response* (NIST Special Publication 800-86). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-86

Nelson, B., Phillips, A., & Steuart, C. (2025). *Guide to computer forensics and investigations* (7th ed.). Cengage.
