# Database Design
## Tables
* AudioClip
   * AudioClipId
   * StartTime
   * EndTime
   * Source
   * SourceTypeId
   * Description
   * Blob
* SourceType
   * Id
   * Description
* Comment
   * CommentId
   * AudioClipId
   * Description