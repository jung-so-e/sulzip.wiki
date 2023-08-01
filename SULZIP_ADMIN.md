### ✔️관리자 페이지 - 회원 관리

- 검색 기능을 통한 회원 정보 조회 (개인정보/가입일/성명)
- 회원 탈퇴 및 삭제


#### 🖥️ code
<details>
<summary>UserRestController.java</summary>
<div markdown="1">

```java

```

</div>
</details>


<details>
<summary>adminDAO.java</summary>
<div markdown="1">

```java
//	============회원관리===============
	
	public List<UserListVO> userList(){
		return sqlsession.selectList("admin.userList");
	}
	
	public List<UserListVO> userId(UserSearchVO userSearchVO) {
		return sqlsession.selectList("admin.userId", userSearchVO);
	}
	
	public List<UserListVO> userName(UserSearchVO userSearchVO) {
		return sqlsession.selectList("admin.userName", userSearchVO);
	}
	
	public List<UserListVO> date(UserSearchVO userSearchVO){
		return sqlsession.selectList("admin.date", userSearchVO);
	}
	
	public List<UserListVO> searchUser(UserSearchVO userSearchVO){
		return sqlsession.selectList("admin.searchUser", userSearchVO);
	}
	
	public void delete(String userId) {
		sqlsession.selectOne("admin.delete", userId);
	}

```

</div>
</details>

<details>
<summary>AdminMapper.xml</summary>
<div markdown="1">

```sql

	<!-- 회원 전체 검색 -->
	<select id="userSelect" resultType="UserListVO">
		select user_name, user_id, user_phone, user_gender, user_registration_date
		from user
	</select>
	
	<!-- 회원 아이디 검색 -->
	<select id="userId" parameterType="UserSearchVO" resultType="UserListVO">
		select user_name, user_id, user_phone, user_gender, user_registration_date
		from user
		where user_id like concat('%', #{keyword}, '%')
	</select>
	
	<!-- 회원 이름 검색 -->
	<select id="userName" parameterType="UserSearchVO" resultType="UserListVO">
		select user_name, user_id, user_phone, user_gender, user_registration_date
		from user
		where user_name like concat('%', #{keyword}, '%')
	</select>
	
	<!-- 가입일 검색 -->
	<select id="date" parameterType="UserSearchVO" resultType="UserListVO">
		select user_name, user_id, user_phone, user_gender, user_registration_date
		from user
		where user_registration_date = #{date}
	</select>
	
	<select id="searchUser" parameterType="UserSearchVO" resultType="UserListVO">
		select user_name, user_id, user_phone, user_gender, user_registration_date
		from user
		where user_status = '1'
			<if test='"1".equals(select)'>
				and user_id like concat('%', #{keyword}, '%')
			</if>
			<if test='"2".equals(select)'>
				and user_name like concat('%', #{keyword}, '%')
			</if>
			<if test='!"".equals(date) '>
				and user_registration_date = #{date}
			</if>
			<if test=' !"N".equals(gender)'>
				and user_gender = #{gender}
			</if>
	</select>

        <!-- 회원탈퇴 -->
	<update id="delete" parameterType="string" >
		update `user`
		set user_status = '0'
		where user_id = #{userId}
	</update>
	
	<!-- 회원 전체 조회2 -->
	<select id="userList" resultType="UserListVO">
		select user_registration_date, user_id, user_name, user_phone, user_gender
		from `user`
		where user_status = '1'
	</select>

```

</div>
</details>

#### 📸 view
<details>
<summary>Image</summary>
<div markdown="1">



</div>
</details>

### ✔️관리자 페이지 - 상 관리

- 상품 올리기 (술키트/재료)
- 분류별 상품 검색
- 상품 삭제


#### 🖥️ code
<details>
<summary>UserRestController.java</summary>
<div markdown="1">

```java

```

</div>
</details>


<details>
<summary>UserService.java</summary>
<div markdown="1">

```java


```

</div>
</details>

<details>
<summary>UserMapper.xml</summary>
<div markdown="1">

```sql



```

</div>
</details>

#### 📸 view
<details>
<summary>Image</summary>
<div markdown="1">



</div>
</details>


### ✔️관리자 페이지 - 주문 관리

- 검색을 통해 조건에 맞는 주문 조회


#### 🖥️ code
<details>
<summary>UserRestController.java</summary>
<div markdown="1">

```java

```

</div>
</details>


<details>
<summary>UserService.java</summary>
<div markdown="1">

```java


```

</div>
</details>

<details>
<summary>UserMapper.xml</summary>
<div markdown="1">

```sql



```

</div>
</details>

#### 📸 view
<details>
<summary>Image</summary>
<div markdown="1">



</div>
</details>

### ✔️관리자 페이지 - 게시판 관리

- 검색을 통한 게시글 정보 조회
- 게시글 목록 삭제
- 해당 게시글 조회 및 게시글 삭제


#### 🖥️ code
<details>
<summary>UserRestController.java</summary>
<div markdown="1">

```java

```

</div>
</details>


<details>
<summary>UserService.java</summary>
<div markdown="1">

```java


```

</div>
</details>

<details>
<summary>UserMapper.xml</summary>
<div markdown="1">

```sql



```

</div>
</details>

#### 📸 view
<details>
<summary>Image</summary>
<div markdown="1">



</div>
</details>
