![스크린샷, 2020-08-16 21-11-03](https://user-images.githubusercontent.com/64069827/90333959-0f0a1a00-e005-11ea-90aa-fd9b4ddbf084.png)

```sql
CREATE TABLE `TALKME`.`user` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `email` VARCHAR(45) NOT NULL,
  `password` VARCHAR(45) NOT NULL,
  `salt` VARCHAR(45) NULL,
  `secretKey` VARCHAR(45) NULL,
  PRIMARY KEY (`id`));

CREATE TABLE `TALKME`.`room` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) NOT NULL,
  `description` VARCHAR(255) NULL,
  `userId` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `userId_idx` (`userId` ASC),
  CONSTRAINT `userId`
    FOREIGN KEY (`userId`)
    REFERENCES `TALKME`.`user` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE);

CREATE TABLE `TALKME`.`question` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `text` TEXT(21844) NOT NULL,
  `roomId` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `roomId_idx` (`roomId` ASC),
  CONSTRAINT `roomId`
    FOREIGN KEY (`roomId`)
    REFERENCES `TALKME`.`room` (`id`)
    ON DELETE CASCADE
    ON UPDATE CASCADE);
```