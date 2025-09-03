#mongodb
users
{
  _id: ObjectId,
  name: "John Doe",
  email: "john@example.com",
  batch: "B42WD",
  mentor_id: ObjectId,
  placement_status: true
}
codekata
{
  user_id: ObjectId,
  problems_solved: 120
}
attendance
{
  user_id: ObjectId,
  date: ISODate("2020-10-20"),
  status: "absent"
}
topics
{
  topic_name: "MongoDB Aggregation",
  date: ISODate("2020-10-15")
}
tasks
{
  task_name: "MongoDB Task",
  topic_id: ObjectId,
  user_id: ObjectId,
  submitted: false,
  date: ISODate("2020-10-20")
}
company_drives
{
  company_name: "Google",
  drive_date: ISODate("2020-10-25"),
  students_appeared: [ObjectId, ObjectId]
}
mentors
{
  name: "Jane Smith",
  mentee_ids: [ObjectId, ObjectId, ...]
}
1. Find all the topics and tasks that are taught in the month of October
db.topics.find({
  date: {
    $gte: ISODate("2020-10-01"),
    $lte: ISODate("2020-10-31")
  }
})

db.tasks.find({
  date: {
    $gte: ISODate("2020-10-01"),
    $lte: ISODate("2020-10-31")
  }
})
2. Find all the company drives which appeared between 15 Oct 2020 and 31-oct-2020
db.company_drives.find({
  drive_date: {
    $gte: ISODate("2020-10-15"),
    $lte: ISODate("2020-10-31")
  }
})
3. Find all the company drives and students who are appeared for the placement.
db.company_drives.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "students_appeared",
      foreignField: "_id",
      as: "appeared_students"
    }
  }
])
4. Find the number of problems solved by the user in codekata
db.codekata.aggregate([
  {
    $lookup: {
      from: "users",
      localField: "user_id",
      foreignField: "_id",
      as: "user"
    }
  },
  {
    $project: {
      _id: 0,
      name: { $arrayElemAt: ["$user.name", 0] },
      problems_solved: 1
    }
  }
])
5. Find all the mentors with who has the mentee's count more than 15
db.mentors.find({
  $expr: {
    $gt: [{ $size: "$mentee_ids" }, 15]
  }
})
6. Find the number of users who are absent and task is not submitted  between 15 oct-2020 and 31-oct-2020
db.attendance.aggregate([
  {
    $match: {
      status: "absent",
      date: {
        $gte: ISODate("2020-10-15"),
        $lte: ISODate("2020-10-31")
      }
    }
  },
  {
    $lookup: {
      from: "tasks",
      let: { userId: "$user_id" },
      pipeline: [
        {
          $match: {
            $expr: {
              $and: [
                { $eq: ["$user_id", "$$userId"] },
                { $eq: ["$submitted", false] },
                { $gte: ["$date", ISODate("2020-10-15")] },
                { $lte: ["$date", ISODate("2020-10-31")] }
              ]
            }
          }
        }
      ],
      as: "unsubmitted_tasks"
    }
  },
  {
    $match: {
      "unsubmitted_tasks.0": { $exists: true }
    }
  },
  {
    $count: "absent_and_unsubmitted"
  }
])
