## 엔티티 클래스에서 Setter, AllargsConstructor 사용을 지양하는 이유

#### 1. 무분별한 새로운 객체 생성 예방
- DB로부터 조회해온 객체가 아니라, 직접 새로운 객체를 생성한 뒤,

```java
User user = new User(); 
user.setId(1L); 
user.setName("홍길동");
user.setEmail(null) ;
```
와 같은 객체를 생성하였다고 한 뒤, 이를 db에 저장하려고 합니다.

이때 JpaRepository의 구현체인 simpleJpaRepository에 따르면,


```java
  @Transactional
  public <S extends T> S save(S entity) {
    Assert.notNull(entity, "Entity must not be null");
    if (this.entityInformation.isNew(entity)) {
      this.entityManager.persist(entity);
      return entity;
    } else {
      return (S)this.entityManager.merge(entity);
    }
  }

```

엔티티 id 가 db에 존재하지 않을 경우에는 persist() 로 db에 영속성 컨텍스트에 저장을 하게 되는데, **만약 id가 존재할 경우에 문제가 발생합니다.**

merge()의 동작방식은 변경해야하는** 필드만 업데이트 되는 방식이 아닌, 전체 데이터를 덮어 씌우게 되는데 **
이때 비영속 객체를 저장하는 과정에서 **잘못된 데이터가 저장될 가능성이 존재합니다.**

따라서 업데이트의 경우에는 merge() 사용보다는, **dirty Checking을 사용해 업데이트 하고 싶은 필드만 업데이트하는 것이 권장**됩니다.

클래스 단위로 해당 setter나 allargsconstructor를 허용하면, 의도치 않게 비영속 객체를 손쉽게 생성할 수 있게 되고

id를 손쉽게 생성할 수 있게 되면서 준영속상태의 객체를 save() 하게 되면 merge()가 실행될 수 있는 가능성이 존재하므로 최대한 merge() 사용을 지양하는 것이 좋습니다.



( db로 부터 조회해온 객체는 영속 상태이므로 setter를 통해 변경 시 dirty checking 가능합니다)


클래스 단위에서의 Builder의 사용도 setter와 AllargsConstructor의 문제점을 동시에 가지고 있으므로, 메소드 단위에서 선언하는 것이 좋습니다.


또한,

- 클래스 단위에서 setter를 추가하게 되면, 외부에서 무분별하게 필드의 값이 변경될 수 있습니다.
- 이렇게 되면, 정확하게 어느 시점에 update 쿼리문이 나가는지 추적하기 어렵습니다.
- 따라서 setter를 changeName이나 changeEmail과 같은 메소드 형태로 사용하는 것이 권장됩니다.

### 결론 : 인적 오류 예방


## 엔티티 클래스에 NoArgsConstructor가 반드시 필요한 이유

#### 1. Jpa가 DB로부터 값을 조회해 올 때 필요합니다.

JPA는 DB로부터 값을 가져올 때, 기본 생성자로 빈 객체를 우선 생성한 뒤, 해당 객체에 값을 채워 반환하도록 되어 있습니다.

#### 2. Lazy 전략 등 프록시 객체를 반환해야 할 때 필요

Lazy로 연관관계가 맺어있을 때, 연관 정보를 조회해올 때는 가상의 프록시 객체를 조회해 오도록 되어있는데, 이때 빈 객체 (Noargsconstructor)가 반드시 필요합니다.

#### NoArgsConstructor에 (AccessLevel.PROTECTED) 가 붙는이유

위와 같이 Lazy일 경우 프록시 객체를 조회해오는 과정에서, 프록시 객체는 조회해올 객체를 상속하는 자식 객체의 형태로 부모의 생성자를 호출하게 되는데,

이 과정에서 AccessLevel 이 private인 경우에 비어있는 생성자 호출에 실패하므로 protected가 붙게 됩니다.

ex) Team <-> Member 가 1: n 관계이고 Lazy 전략을 사용할 때

Member를 조회시에 Team 객체는 가상의 프록시 객체로 조회하게 되는데, 이때 ProxyTeam extends Team 형태의 프록시 객체를 조회해 오게 됩니다.

ProxyTeam 객체가 Team 의 noArgsConstructor 즉 빈 생성자를 호출해야 하는데, 생성자가 private인 경우 자식은 부모의 생성자에 접근 할 수 없게 되어 오류 발생합니다.
