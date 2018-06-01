## Swagger Documentation

http://docker-dns-aws:10000/swagger-ui.html

## Skill Service Endpoints

### Skill
* Method: findAll()
  * HTTP Method: GET
  * Endpoint: ${context}/skill
* Method: findByName(name)
  * HTTP Method: GET
  * Endpoint: ${context}/skill/name/${name}
* Method: findById(id) 
  * HTTP Method: GET
  * Endpoint: ${context}/skill/${id}  
* Method: findAllActive() 
  * HTTP Method: GET
  * Endpoint: ${context}/skill/active
* Method: save() 
  * HTTP Method: POST
  * Endpoint: ${context}/skill
* Method: create(skill) 
  * HTTP Method: POST
  * Endpoint: ${context}/skill
* Method: updateByName(name) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skill/name/${name}
* Method: updateById(id) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skill/${id}
* Method: delete(id) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skill/${id}
* Method: delete(name) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skill/name/${name}
* Method: deactivateBySkillName(name) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skill/name/${name}
* Method: deactivateBySkillId(id) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skill/${id}

### Skill Type
* Method: findAll()
  * HTTP Method: GET
  * Endpoint: ${context}/skillType
* Method: findByName(name)
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/name/${name}
* Method: findById(id) 
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/${id}  
* Method: findAllActive() 
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/active
* Method: findSkill(name)
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/name/${name}
* Method: findSkill(id) 
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/${id}
* Method: findAllActive() 
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/active
* Method: getSkillTypeBuckets(id)
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/getSkillTypeBuckets/${id}
* Method: getSkillTypeBucketWithWeights(id)
  * HTTP Method: GET
  * Endpoint: ${context}/skillType/getSkillType/${id}
* Method: save() 
  * HTTP Method: POST
  * Endpoint: ${context}/skillType
* Method: create(skillType) 
  * HTTP Method: POST
  * Endpoint: ${context}/skillType
* Method: update(skillType, name) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skillType/name/${name}
* Method: update(skillType, id) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skillType/${id}
* Method: updateSkills(skillTypeName, skillName) 
  * HTTP Method: PUT
  * Endpoint: ${context}/skillType/name/${skillTypeName}/skill/name/${skillName}
* Method: updateSkills(skillTypeId, skillId) 
  * HTTP Method: PUT
  * Endpoint: ${context}/${skillTypeId}/skill/${skillId}
* Method: delete(id) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skilltype/${id}
* Method: delete(name) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/skilltype/name/${name}

## Batch Service Endpoints

* Method: findAll()
  * HTTP Method: GET
  * Endpoint: ${context}/batches
* Method: findById(id)
  * HTTP Method: GET
  * Endpoint: ${context}/batches/{id}
* Method: findByTrainerId(id)
  * HTTP Method: GET
  * Endpoint: ${context}/batches/trainers/{id}
* Method: save() 
  * HTTP Method: POST
  * Endpoint: ${context}/batches
* Method: update() 
  * HTTP Method: PUT
  * Endpoint: ${context}/batches
* Method: delete(id) 
  * HTTP Method: DELETE
  * Endpoint: ${context}/batches/${id}

## User Service Endpoints

### User
* Method: getAllUsers()
  * HTTP Method: GET
  * Endpoint: ${context}/users
* Method: findUserById(id)
  * HTTP Method: GET
  * Endpoint: ${context}/users/${id}
* Method: findByName(firstName,lastName)
  * HTTP Method: GET
  * Endpoint: ${context}/users/name/${firstName}/${lastName}
* Method: getAllUserRoles()
  * HTTP Method: GET
  * Endpoint: ${context}/users/roles
* Method: findUserByEmail(email)
  * HTTP Method: GET
  * Endpoint: ${context}/users/email/${email}
* Method: createUser(user)
  * HTTP Method: POST
  * Endpoint: ${context}/users
* Method: updateUser(user)
  * HTTP Method: PUT
  * Endpoint: ${context}/users
* Method: makeInactive(user)
  * HTTP Method: PUT
  * Endpoint: ${context}/users/inactivate

### Trainee
* Method: getAll()
  * HTTP Method: GET
  * Endpoint: ${context}/trainees
* Method: findByUserId(userId)
  * HTTP Method: GET
  * Endpoint: ${context}/trainees/${userId}
* Method: findByEmail(email)
  * HTTP Method: GET
  * Endpoint: ${context}/trainees/email${email}
* Method: findAllByBatch(id)
  * HTTP Method: GET
  * Endpoint: ${context}/trainees/batch/${id}
* Method: findAllByBatchAndStatus(id,status)
  * HTTP Method: GET
  * Endpoint: ${context}/trainees/batch/${id}/status/${status}
* Method: createTrainee(trainee)
  * HTTP Method: POST
  * Endpoint: ${context}/trainees
* Method: updateTrainee(trainee)
  * HTTP Method: PUT
  * Endpoint: ${context}/trainees
* Method: deleteTrainee(trainee)
  * HTTP Method: DELETE
  * Endpoint: ${context}/trainees

### Trainer
* Method: getAll()
  * HTTP Method: GET
  * Endpoint: ${context}/trainers
* Method: findTrainerById(id)
  * HTTP Method: GET
  * Endpoint: ${context}/trainers/${id}
* Method: findTrainerByEmail(email)
  * HTTP Method: GET
  * Endpoint: ${context}/trainers/email/${email}
* Method: findByName(firstName,lastName)
  * HTTP Method: GET
  * Endpoint: ${context}/trainers/name/${firstName}/${lastName}
* Method: getAllTitles()
  * HTTP Method: GET
  * Endpoint: ${context}/trainers/titles
* Method: registerTrainer(trainer)
  * HTTP Method: POST
  * Endpoint: ${context}/trainers
* Method: promote(trainer)
  * HTTP Method: POST
  * Endpoint: ${context}/trainers/promote
* Method: updateTrainer(trainer)
  * HTTP Method: PUT
  * Endpoint: ${context}/trainers
* Method: deleteByTrainerId(id)
  * HTTP Method: DELETE
  * Endpoint: ${context}/trainers/${id}

## Location Service Endpoints
### Location
* Method: getAllLocations()
  * HTTP Method: GET
  * Endpoint: ${this.context}/locations/
* Method: getLocationById(locationId: number)
  * HTTP Method: GET
  * Endpoint: ${this.context}/locations/${locationId}
* Method: postLocation()
  * HTTP Method: POST
  * Endpoint: ${this.context}/locations/
* Method: putLocationById(locationId: number)
  * HTTP Method: PUT
  * Endpoint: ${this.context}/locations/${locationId}
* Method: deleteLocationById(locationId: number)
  * HTTP Method: POST
  * Endpoint: ${this.context}/locations/${locationId}

### Building
* Method: getAllBuildings()
  * HTTP Method: GET
  * Endpoint: ${this.context}/buildings/
* Method: getBuildingsByLocationId(locationId: number)
  * HTTP Method: GET
  * Endpoint: ${this.context}/buildings/location/${locationId}
* Method: getBuildingById(buildingId: number)
  * HTTP Method: GET
  * Endpoint: ${this.context}/buildings/${buildingId}
* Method: postBuilding()
  * HTTP Method: POST
  * Endpoint: ${this.context}/buildings/
* Method: putBuildingById(buildingId: number)
  * HTTP Method: PUT
  * Endpoint: ${this.context}/buildings/

### Room
* Method: getAllRooms()
  * HTTP Method: GET
  * Endpoint: ${this.context}/rooms/
* Method: getRoomById(roomId: number)
  * HTTP Method: GET
  * Endpoint: ${this.context}/rooms/${roomId}
* Method: getRoomsByBuildingId(buildingId: number)
  * HTTP Method: GET
  * Endpoint: ${this.context}/rooms/building/${buildingId}
* Method: postRoom()
  * HTTP Method: POST
  * Endpoint: ${this.context}/rooms/
* Method: putRoomById(roomId: number)
  * HTTP Method: PUT
  * Endpoint: ${this.context}/rooms/${roomId}

### Unavailability
* Method: getAllUnavailabilities()
  * HTTP Method: GET
  * Endpoint: ${this.context}/unavailabilities/
* Method: postRoom()
  * HTTP Method: POST
  * Endpoint: ${this.context}/unavailabilities/

## Question Service Endpoints

### Question
* Method: getBucketQuestions(bucketId)
  * HTTP Method: GET
  * Endpoint: ${context}/questions/bucket/${bucketId}
* Method: getAllTags()
  * HTTP Method: GET
  * Endpoint: ${context}/questions/tags
* Method: getTagsByQuestionId(id)
  * HTTP Method: GET
  * Endpoint: ${context}/questions/tags/question/${id}
* Method: createQuestion(question)
  * HTTP Method: POST
  * Endpoint: ${context}/questions
* Method: filterQuestions(skillTypeTag)
  * HTTP Method: POST
  * Endpoint: ${context}/questions/filter
* Method: createNewTag(tag)
  * HTTP Method: POST
  * Endpoint: ${context}/questions/tags
* Method: updateQuestion(questionTag)
  * HTTP Method: PUT
  * Endpoint: ${context}/questions
* Method: activateQuestion(id)
  * HTTP Method: PUT
  * Endpoint: ${context}/questions/${id}/activate
* Method: deactivateQuestion(id)
  * HTTP Method: PUT
  * Endpoint: ${context}/questions/${id}/deactivate

## Question Bucket Service Endpoints

### Question Bucket
* Method: getAllBuckets()
  * HTTP Method: GET
  * Endpoint: ${context}/buckets
* Method: getBucketByBucketId(id)
  * HTTP Method: GET
  * Endpoint: ${context}/buckets/${id}
* Method: createNewBucket(bucket)
  * HTTP Method: POST
  * Endpoint: ${context}/buckets
* Method: updateBucket(bucket)
  * HTTP Method: PUT
  * Endpoint: ${context}/buckets

