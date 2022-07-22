```
store = {
  session: {},
  tasks: {
    taskId: {
      taskData,
      tags: [array_of_tags_ids]
    }
  },
  tags: {
    tagId: {
      tasks: [array_of_tasks_ids]
    }
  },
  reviews: {
    reviewId: {
      reviewData
    }
  }
}
```