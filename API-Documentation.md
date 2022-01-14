# API Routes

## Shakas (likes)
* A logged in user can shaka/unshaka a hobbyPost with visible confirmation without the page refreshing.

   * POST /api/hobbyPost/:id/shakas
   * DELETE /api/hobbyPost/:id/shakas


## Comments
* A logged in user can comment or delete their comment with visible confirmation without the page refreshing. 

  * POST /api/hobbyPost/:id/comments
  * DELETE /api/comments/:id
