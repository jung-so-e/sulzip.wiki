### ✔️관리자 페이지 - 회원 관리

- 검색 기능을 통한 회원 정보 조회 (개인정보/가입일/성명)
- 회원 탈퇴 및 삭제


#### 🖥️ code
<details>
<summary>AdminFrontController.java</summary>
<div markdown="1">

```java
package com.sulzip.app.admin;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class AdminFrontController extends HttpServlet{
	@Override
	protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		doProcess(req, resp);
	}
	
	@Override
	protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		doProcess(req, resp);
	}
	
	protected void doProcess(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		String target = req.getRequestURI().substring(req.getContextPath().length());
		System.out.println(target);
		switch(target) {
		case "/admin/product.adm":
			new AdminProductController().execute(req, resp);
			break;
		case "/admin/search.adm":
			new AdminSearchOkController().execute(req, resp);
			break;
		case "/admin/sulkitUpload.adm":
			new AdminSulkitUploadController().execute(req, resp);
			break;
		case "/admin/sulkitUploadOk.adm":
			new AdminSulkitUploadOkController().execute(req, resp);
			break;
		case "/admin/productUpload.adm":
			new AdminProductUploadController().execute(req, resp);
			break;
		case "/admin/alcoholUploadOk.adm":
			new AdminAlcoholUploadOkController().execute(req, resp);
			break;
		case "/admin/ingredientsUploadOk.adm":
			new AdminIngredientsUploadOkController().execute(req, resp);
			break;
		case "/admin/suppliesUploadOk.adm":
			new AdminSuppliesUploadOkController().execute(req, resp);
			break;
		case "/admin/productDelete.adm":
			new AdminProductDeleteController().execute(req, resp);
			break;
		case "/admin/user.adm":
			new AdminUserController().execute(req,resp);
			break;
		case "/admin/userSearch.adm":
			new AdminUserSearchOkController().execute(req, resp);
			break;
		case "/admin/userDeleteOk.adm":
			new AdminUserDeleteOkController().execute(req, resp);
			break;
		case "/admin/board.adm":
			new AdminBoardController().execute(req, resp);
			break;
		case "/admin/boardSearch.adm":
			new AdminBoardSearchOKController().execute(req, resp);
			break;
		case "/admin/boardDelete.adm":
			new AdminBoardDeleteController().execute(req, resp);
			break;
		case "/admin/CBoardDelete.adm":
			new AdminCBoardDeleteController().execute(req, resp);
			break;
		case "/admin/order.adm":
			new AdminOrderController().execute(req, resp);
			break;
		case "/admin/orderSearch.adm":
			new AdminOrderSearchOkController().execute(req, resp);
			break;
		
		}
	}
}

```

</div>
</details>

<details>
<summary>AdminSearchOkController.java</summary>
<div markdown="1">

```java

public class AdminUserSearchOkController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		resp.setContentType("application/json;charset=utf-8");
		
		AdminDAO adminDAO = new AdminDAO();
		UserListVO userListVO = new UserListVO();
		UserSearchVO userSearchVO = new UserSearchVO();
		
		Gson gson = new Gson();
		JsonArray search = new JsonArray();
		PrintWriter out = resp.getWriter();
		
		String keyword = req.getParameter("keyword");
		String select = req.getParameter("select");
		String date = req.getParameter("date");
		String gender = req.getParameter("gender");
		
		userSearchVO.setKeyword(keyword);
		userSearchVO.setSelect(select);
		userSearchVO.setDate(date);
		userSearchVO.setGender(gender);
		
	
		List<UserListVO> userList = adminDAO.searchUser(userSearchVO);

		for(UserListVO user : userList) {
			String jsonString = gson.toJson(user);
			search.add(JsonParser.parseString(jsonString));
		}
		
		
		out.print(search.toString());
		out.close();
	}
}

```

</div>
</details>


<details>
<summary>AdminUserController.java</summary>
<div markdown="1">

```java

public class AdminUserController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		UserListVO userListVO = new UserListVO();
		UserDTO userDTO = new UserDTO();
		
	
		
		List<UserListVO> userList = adminDAO.userList();
		
		req.setAttribute("userList", userList);
		
		
		
		req.getRequestDispatcher("/app/admin/adminuser.jsp").forward(req, resp);
		
	}

}

```

</div>
</details>

<details>
<summary>AdminUserDeleteOkController.java</summary>
<div markdown="1">

```java

public class AdminUserDeleteOkController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		UserListVO userListVO = new UserListVO();
		UserDTO userDTO = new UserDTO();
		
		String[] userList = req.getParameterValues("userList");
		
		
		
		for(String userId : userList) {
			adminDAO.delete(userId);
		
		}
		
		List<UserListVO> userLists = adminDAO.userList();
		
		req.setAttribute("userList", userLists);
		
		
	}

}

```

</div>
</details>


<details>
<summary>AdminDAO.java</summary>
<div markdown="1">

```java
//	============회원 관리===============
	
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

### ✔️관리자 페이지 - 상품 관리

- 상품 올리기 (술키트/재료)
- 분류별 상품 검색
- 상품 삭제


#### 🖥️ code
<details>
<summary>AdminProductController.java</summary>
<div markdown="1">

```java
public class AdminProductController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		ProductDTO productDTO = new ProductDTO();
		SulkitDTO sulkitDTO = new SulkitDTO();
		AdminDAO adminDAO = new AdminDAO();
		ProductVO productVO = new ProductVO();
		
//		카테고리별 상품 개수
		int total = adminDAO.sulkit();
		int aTotal = adminDAO.product(2);
		int iTotal = adminDAO.product(3);
		int sTotal = adminDAO.product(4);
		int dataTotal = total + aTotal + iTotal + sTotal;
		
		req.setAttribute("sulkit", total);
		req.setAttribute("atotal", aTotal);
		req.setAttribute("itotal", iTotal);
		req.setAttribute("stotal", sTotal);
		req.setAttribute("dataTotal", dataTotal);
		
//		전체 상품 목록
		List<ProductVO> sulkitList = adminDAO.sulkitList();
		List<ProductVO> productList = adminDAO.productList();
		
		
		
		req.setAttribute("sulkitList", sulkitList);
		req.setAttribute("productList", productList);
		req.setAttribute("sulkit2", sulkitDTO);
		
		
		List<ProductVO> joined = new ArrayList<ProductVO>();
		joined.addAll(sulkitList);
		joined.addAll(productList);
		
		req.setAttribute("joined", joined);
		
		req.getRequestDispatcher("/app/admin/adminproduct.jsp").forward(req, resp);
	}

}
```

</div>
</details>

<details>
<summary>AdminProductUploadController.java</summary>
<div markdown="1">

```java
public class AdminProductUploadController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		
		
		req.getRequestDispatcher("/app/admin/productupload.jsp").forward(req, resp);
	}

}

```

</div>
</details>


<details>
<summary>AdminProductDeleteController.java</summary>
<div markdown="1">

```java
public class AdminProductDeleteController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		ProductDTO productDTO = new ProductDTO();
		SulkitDTO sulkitDTO = new SulkitDTO();
		PsBridgeDTO psBridgeDTO = new PsBridgeDTO();
		
		String[] productList = req.getParameterValues("productNumber");
		
		
		for(String product : productList) {
			int productNumber = Integer.valueOf(product);
			
			if(Integer.valueOf(productNumber) <= 100) {
				psBridgeDTO.setSulkitNumber(productNumber);
				sulkitDTO.setSulkitNumber(productNumber);
				
				adminDAO.psBridgeDelete(psBridgeDTO);
				adminDAO.sulkitDelete(sulkitDTO);
			}else{
				productDTO.setProductNumber(productNumber);
				
				adminDAO.productDelete(productDTO);
			}
		}
	}
}

```

</div>
</details>


<details>
<summary>AdminDAO.java</summary>
<div markdown="1">

```java
public int product(int categoryNumber) {
		return sqlsession.selectOne("admin.product", categoryNumber);
	}
	
	public List<ProductVO> sulkitList(){
		return sqlsession.selectList("admin.sulkitList");
	}
	
	public List<ProductVO> productList(){
		return sqlsession.selectList("admin.productList");
	}
	
	public List<ProductVO> searchPro(SearchVO searchVO){
		return sqlsession.selectList("admin.searchPro", searchVO);
	}
	
	public List<ProductVO> searchSul(SearchVO searchVO){
		return sqlsession.selectList("admin.searchSul", searchVO);
	}
	
	public List<ProductVO> searchProAll(SearchVO searchVO){
		return sqlsession.selectList("admin.searchProAll", searchVO);
	}
	
	public List<ProductVO> searchProEng(SearchVO searchVO){
		return sqlsession.selectList("admin.searchProEng", searchVO);
	}
	
	public List<ProductVO> searchSulEng(SearchVO searchVO){
		return sqlsession.selectList("admin.searchSulEng", searchVO);
	}
	
	public List<ProductVO> searchProAllEng(SearchVO searchVO){
		return sqlsession.selectList("admin.searchProAllEng", searchVO);
	}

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
