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

![image](https://github.com/jung-so-e/sulzip/assets/126244834/83979297-50a6-4659-b989-d65dea556194)

</div>
</details>

***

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
<summary>AdminAlcoholUploadOkController.java</summary>
<div markdown="1">

```java
public class AdminAlcoholUploadOkController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		ProductDTO productDTO = new ProductDTO();
		
		HttpSession session = req.getSession();

		String uploadPath = req.getSession().getServletContext().getRealPath("/") + "assets/img/alcohol/";
		int fileSize = 1024 * 1024 * 5; // 5mb
		MultipartRequest multipartReq = new MultipartRequest(req, uploadPath, fileSize, "utf-8",
				new DefaultFileRenamePolicy());
		String categoryNum = multipartReq.getParameter("category");
		
		productDTO.setProductNameKor(multipartReq.getParameter("productNameKor"));
		productDTO.setProductNameEng(multipartReq.getParameter("productNameEng"));
		productDTO.setProductPrice(Integer.valueOf(multipartReq.getParameter("productPrice")) );
		productDTO.setCategoryNumber(multipartReq.getParameter("category"));
		
		Enumeration<String> fileNames = multipartReq.getFileNames();

		while (fileNames.hasMoreElements()) {

			String name = fileNames.nextElement();
			

			String productFile = multipartReq.getFilesystemName(name);
			if (productFile == null) {
				continue;
				
			}
			productDTO.setProductSystemName(productFile);
		}
		
		adminDAO.productUpload(productDTO);

//		업로드 후 작성된 글로 이동
		resp.sendRedirect("/product/alcohol.prd");
		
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
<!-- 상품 전체 검색 -->
	<select id="sulkitList" resultType="ProductVO">
		select sulkit_number "number", sulkit_name_kor "name_kor", sulkit_name_eng "name_eng", sulkit_price "price" from sulkit s
	</select>
	
	<select id="productList" resultType="ProductVO">
		select product_number "number" , category_number  "category", product_name_kor "name_kor" , product_name_eng "name_eng" , product_price  price
		from product 
	</select>
	
	<!-- 국문검색 -->
	<select id="searchProAll"  parameterType="SearchVO" resultType="ProductVO">
		select product_number "number" , category_number  "category", product_name_kor "name_kor" , product_name_eng "name_eng" , product_price  price
		from product 
		where product_name_kor like concat('%', #{keyword}, '%')
	</select>
	
	<select id="searchPro" parameterType="SearchVO" resultType="ProductVO">
		select product_number "number" , category_number  "category", product_name_kor "name_kor" , product_name_eng "name_eng" , product_price  price
		from product 
		where category_number = #{category} and product_name_kor like concat('%', #{keyword}, '%')
	</select>
	
	<select id="searchSul" parameterType="SearchVO" resultType="ProductVO">
		select sulkit_number "number", sulkit_name_kor "name_kor", sulkit_name_eng "name_eng", sulkit_price "price" from sulkit s
		where sulkit_name_kor like concat('%', #{keyword}, '%')
	</select>
	
	
	
	<!-- 영문검색 -->
	<select id="searchProAllEng"  parameterType="SearchVO" resultType="ProductVO">
		select product_number "number" , category_number  "category", product_name_kor "name_kor" , product_name_eng "name_eng" , product_price  price
		from product 
		where product_name_eng like concat('%', #{keyword}, '%')
	</select>
	
	<select id="searchProEng" parameterType="SearchVO" resultType="ProductVO">
		select product_number "number" , category_number  "category", product_name_kor "name_kor" , product_name_eng "name_eng" , product_price  price
		from product 
		where category_number = #{category} and product_name_eng like concat('%', #{keyword}, '%')
	</select>
	
	<select id="searchSulEng" parameterType="SearchVO" resultType="ProductVO">
		select sulkit_number "number", sulkit_name_kor "name_kor", sulkit_name_eng "name_eng", sulkit_price "price" from sulkit s
		where sulkit_name_eng like concat('%', #{keyword}, '%')
	</select>


	<!-- 카테고리별 상품 개수 조회 -->
	<select id="sulkit" resultType="_int">
		select count(sulkit_number) from sulkit
	</select>
	
	<select id="product" parameterType="_int" resultType="_int">
		select count(product_number) from product p 
		where category_number = #{categoryNumber}
	</select>

	<!-- 술키트 업로드 -->
	<select id="category" parameterType="_int" resultType="ProductDTO">
		select product_number, product_name_kor, product_system_name
		from product
		where category_number = #{categoryNumber}
	</select>
	
	<insert id="insert" parameterType="SulkitDTO">
		insert into sulkit
		(sulkit_name_kor, sulkit_name_eng, sulkit_desc, sulkit_recipe, sulkit_price, sulkit_img)
		values(#{sulkitNameKor}, #{sulkitNameEng}, #{sulkitDesc}, #{sulkitRecipe}, #{sulkitPrice}, #{sulkitImg});
	</insert>
	
	<select id="ingre" parameterType="_int" resultType="SulkitUploadVO">
		select p2.product_name_kor , p2.product_system_name , p.psBridge_vol 
		from psbridge p , product p2
		where p.sulkit_number = #{sulkitNumber} and p.product_number = p2.product_number
	</select>
	
	<select id="getSequence" resultType="_int">
		select last_insert_id()
	</select>

        <!-- 상품 등록 -->
	<insert id="productUpload" parameterType="ProductDTO">
		insert into product
		(product_name_kor, product_name_eng, product_price, product_alcohol_degree, category_number, product_system_name)
		values(#{productNameKor}, #{productNameEng}, #{productPrice}, #{productAlcoholDegree}, #{categoryNumber},
		#{productSystemName})
	</insert>
	
	<!-- 상품 삭제 -->
	<delete id="sulkitDelete" parameterType="SulkitDTO">
		delete from sulkit
		where sulkit_number= #{sulkitNumber}
	</delete>
	
	<delete id="productDelete" parameterType="ProductDTO">
		delete from product
		where product_number= #{productNumber}
	</delete>
	
	<delete id="psBridgeDelete" parameterType="PsBridgeDTO">
		delete from psbridge
		where sulkit_number= #{sulkitNumber}
	</delete>


```

</div>
</details>

#### 📸 view
<details>
<summary>Image</summary>
<div markdown="1">


![image](https://github.com/jung-so-e/sulzip/assets/126244834/9d8e1851-7d8e-4bdf-9a4a-030c2ea8b2f8)


</div>
</details>

***


### ✔️관리자 페이지 - 주문 관리

- 검색을 통해 조건에 맞는 주문 조회


#### 🖥️ code
<details>
<summary>AdminOrderControllerController.java</summary>
<div markdown="1">

```java
public class AdminOrderController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		OrderVO orderVO = new OrderVO();
		
		List<OrderVO> orderList = adminDAO.orderSelect();
		
		System.out.println(orderList);
		
		req.setAttribute("orderList", orderList);
		
		req.getRequestDispatcher("/app/admin/adminorder.jsp").forward(req, resp);
	}

}
```

</div>
</details>

<details>
<summary>AdminOrderSearchOkController.java</summary>
<div markdown="1">

```java
public class AdminOrderSearchOkController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		OrderVO orderVO = new OrderVO();
		OrderSearchVO orderSearchVO = new OrderSearchVO();
		
		Gson gson = new Gson();
		
		resp.setContentType("application/json; charset=utf-8");
		PrintWriter out = resp.getWriter();
		
		
		String date = req.getParameter("date");
		String keyword = req.getParameter("keyword");
		String select = req.getParameter("select");
		
		orderSearchVO.setDate(date);
		orderSearchVO.setKeyword(keyword);
		orderSearchVO.setSelect(select);
		
		
			List<OrderVO> orderList = adminDAO.orderDate(orderSearchVO);
			
			
			String result = gson.toJson(orderList);
			
			
		out.print(result.toString());
		out.close();
	}

}
```

</div>
</details>



<details>
<summary>AdminDAO.java</summary>
<div markdown="1">

```java

//	============주문관리===============
	
	public List<OrderVO> orderSelect(){
		return sqlsession.selectList("admin.orderSelect");
	}
	
	public List<OrderVO> orderDate(OrderSearchVO orderSearchVO){
		return sqlsession.selectList("admin.orderDate", orderSearchVO);
	}
	
	public List<OrderVO> searchId(OrderSearchVO orderSearchVO){
		return sqlsession.selectList("admin.searchId", orderSearchVO);
	}
	
	public List<OrderVO> searchName(OrderSearchVO orderSearchVO){
		return sqlsession.selectList("admin.searchName", orderSearchVO);
	}
	
```

</div>
</details>

<details>
<summary>AdminMapper.xml</summary>
<div markdown="1">

```sql

<!-- 주문 조회 -->
	<select id="orderSelect" resultType="OrderVO">
		select o.order_date , o.order_number , u.user_name, p.product_name_kor , c.product_total_price, o.order_pay from cart c join `order` o 
		on c.user_number = o.user_number
		join `user` u 
		on o.user_number = u.user_number 
		join product p 
		on p.product_number = c.product_number
	</select>
	
	<!-- 날짜별 주문 조회 -->
	<select id="orderDate" parameterType="OrderSearchVO" resultType="OrderVO">
		select date_format(o.order_date, '%Y-%m-%d') order_date , o.order_number , u.user_name, p.product_name_kor , c.product_total_price, o.order_pay 
		from cart c join `order` o 
		on c.user_number = o.user_number
		join `user` u 
		on o.user_number = u.user_number 
		join product p 
		on p.product_number = c.product_number
		<where>
			<if test='"2".equals(select)'>
				u.user_id like concat('%', #{keyword}, '%')
			</if>
			<if test='"1".equals(select)'>
				u.user_name like concat('%', #{keyword}, '%')
			</if>
			<if test='!"".equals(date)'>
				and o.order_date = #{date}
			</if>
		</where>
		
		<!-- where o.order_date = #{date} -->
	</select>
	
	<!-- 회원 아이디로 검색 -->
	<select id="searchId" parameterType="OrderSearchVO" resultType="OrderVO">
		select o.order_date , o.order_number , u.user_name, p.product_name_kor , c.product_total_price, o.order_pay from cart c join `order` o 
		on c.user_number = o.user_number
		join `user` u 
		on o.user_number = u.user_number 
		join product p 
		on p.product_number = c.product_number
		where u.user_id  = like concat('%', #{keyword}, '%')
	</select>
	
	<!-- 회원 이름으로 검색 -->
	<select id="searchName" parameterType="OrderSearchVO" resultType="OrderVO">
		select o.order_date , o.order_number , u.user_name, p.product_name_kor , c.product_total_price, o.order_pay from cart c join `order` o 
		on c.user_number = o.user_number
		join `user` u 
		on o.user_number = u.user_number 
		join product p 
		on p.product_number = c.product_number
		where u.user_name  = like concat('%', #{keyword}, '%')
	</select>

```

</div>
</details>

#### 📸 view
<details>
<summary>Image</summary>
<div markdown="1">

![image](https://github.com/jung-so-e/sulzip/assets/126244834/4ba6742a-7185-480c-9535-1c670f80576a)


</div>
</details>

***

### ✔️관리자 페이지 - 게시판 관리

- 검색을 통한 게시글 정보 조회
- 게시글 목록 삭제
- 해당 게시글 조회 및 게시글 삭제


#### 🖥️ code
<details>
<summary>AdminBoardController.java</summary>
<div markdown="1">

```java
public class AdminBoardController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		BoardVO boardVO = new BoardVO();
		BoardSearchVO boardSearchVO = new BoardSearchVO();
		
		List<BoardVO> myRecipeList = adminDAO.selectMyRecipeAll();
		
		req.setAttribute("myRecipeList", myRecipeList);
		
		req.getRequestDispatcher("/app/admin/adminboard.jsp").forward(req, resp);
		
	}

}
```

</div>
</details>

<details>
<summary>AdminBoardSearchOKController.java</summary>
<div markdown="1">

```java
public class AdminBoardSearchOKController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		
		System.out.println("들어옴");
		resp.setContentType("application/json;charset=utf-8");
		
		AdminDAO adminDAO = new AdminDAO();
		BoardVO boardVO = new BoardVO();
		BoardSearchVO boardSearchVO = new BoardSearchVO();
		UserDTO userDTO = new UserDTO();
		
		
		Gson gson = new Gson();
		JsonArray search = new JsonArray();
		PrintWriter out = resp.getWriter();
		
		
		String keyword = req.getParameter("keyword");
		String select = req.getParameter("select");
		String category = req.getParameter("category");
		
		boardSearchVO.setKeyword(keyword);
		boardSearchVO.setSelect(select);
		boardSearchVO.setCategory(category);
		
		if(category.equals("M")) {
			
			if(select.equals("1")) {
			List<BoardVO> myRecipeName = adminDAO.myRecipeName(boardSearchVO);
			
			
			for(BoardVO board : myRecipeName) {
				String jsonString = gson.toJson(board);
				search.add(JsonParser.parseString(jsonString));
			}
		}else if(select.equals("2")) {
			List<BoardVO> myRecipeId = adminDAO.myRecipeId(boardSearchVO);
			
			for(BoardVO board : myRecipeId) {
				String jsonString = gson.toJson(board);
				search.add(JsonParser.parseString(jsonString));
			}
			
		}else {
			List<BoardVO> myRecipeList = adminDAO.selectMyRecipeAll();
			
			for(BoardVO board : myRecipeList) {
				String jsonString = gson.toJson(board);
				search.add(JsonParser.parseString(jsonString));
			}
		}
			
		}else if(category.equals("C")) {
			
			if(select.equals("1")) {
				List<BoardVO> clientName = adminDAO.clientName(boardSearchVO);
				
				for(BoardVO board : clientName) {
					String jsonString = gson.toJson(board);
					search.add(JsonParser.parseString(jsonString));
				}
			}else if(select.equals("2")) {
				List<BoardVO> clientId = adminDAO.clientId(boardSearchVO);
				
				for(BoardVO board : clientId) {
					String jsonString = gson.toJson(board);
					search.add(JsonParser.parseString(jsonString));
				}
			}else {
				List<BoardVO> clientList = adminDAO.selectClientAll();
				
				for(BoardVO board : clientList) {
					String jsonString = gson.toJson(board);
					search.add(JsonParser.parseString(jsonString));
				}
			}
			
		}
		

		out.print(search.toString());
		out.close();
		
	}
	

}
```

</div>
</details>

<details>
<summary>AdminBoardDeleteController.java</summary>
<div markdown="1">

```java
public class AdminBoardDeleteController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		MyRecipeDTO myRecipeDTO = new MyRecipeDTO();
		FileDTO fileDTO = new FileDTO();
		PmBridgeDTO pmBridgeDTO = new PmBridgeDTO();

		int myRecipeNumber = Integer.valueOf(req.getParameter("myRecipeNumber"));
		
		fileDTO.setMyRecipeNumber(myRecipeNumber);
		pmBridgeDTO.setMyRecipeNumber(myRecipeNumber);
		myRecipeDTO.setMyRecipeNumber(myRecipeNumber);
		
		
		adminDAO.fileDel(fileDTO);
		adminDAO.pmBridgeDel(pmBridgeDTO);
		adminDAO.myRecipeDel(myRecipeDTO);
		
		
	}

}
```

</div>
</details>


<details>
<summary>AdminCBoardDeleteController.java</summary>
<div markdown="1">

```java
public class AdminCBoardDeleteController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		ClientBoardDTO clientDTO = new ClientBoardDTO();
		
		int boardNumber = Integer.valueOf(req.getParameter("boardNumber"));
		
		clientDTO.setBoardNumber(boardNumber);
		
		adminDAO.clientDel(clientDTO);
		
	}

}
```

</div>
</details>



<details>
<summary>AdminDAO.java</summary>
<div markdown="1">

```java
//	============글 삭제===============
	public void myRecipeDel(MyRecipeDTO myRecipeDTO) {
		sqlsession.delete("admin.myRecipeDel", myRecipeDTO);
	}
	
	public void fileDel(FileDTO fileDTO) {
		sqlsession.delete("admin.fileDel", fileDTO);
	}
	
	public void pmBridgeDel(PmBridgeDTO pmBridgeDTO) {
		sqlsession.delete("admin.pmBridgeDel", pmBridgeDTO);
	}
	
	public void clientDel(ClientBoardDTO clientDTO) {
		sqlsession.delete("admin.clientDel", clientDTO);
	}

       //	============게시판관리===============
	
	public List<BoardVO> selectMyRecipeAll(){
		return sqlsession.selectList("admin.selectMyRecipeAll");
	}
	
	public List<BoardVO> selectClientAll(){
		return sqlsession.selectList("admin.selectClientAll");
	}
	
	public List<BoardVO> myRecipeName(BoardSearchVO boardSearchVO){
		return sqlsession.selectList("admin.myRecipeName", boardSearchVO);
	}
	
	public List<BoardVO> clientName(BoardSearchVO boardSearchVO){
		return sqlsession.selectList("admin.clientName", boardSearchVO);
	}
	
	public List<BoardVO> myRecipeId(BoardSearchVO boardSearchVO){
		return sqlsession.selectList("admin.myRecipeId", boardSearchVO);
	}
	
	public List<BoardVO> clientId(BoardSearchVO boardSearchVO){
		return sqlsession.selectList("admin.clientId", boardSearchVO);
	}

```

</div>
</details>

<details>
<summary>AdminMapper.xml</summary>
<div markdown="1">

```sql

        <!-- 게시판 전체 리스트 -->
	<select id="selectMyRecipeAll" resultType="BoardVO">
		select myRecipe_name_kor title, u.user_id id, myRecipe_number number
		from myrecipe m join `user` u 
		on m.user_number = u.user_number
	</select>
	<select id="selectClientAll" resultType="BoardVO">
		select board_title title , u.user_id id, board_number number
		from client_board cb join `user` u 
		on cb.user_number = u.user_number
	</select>
	
	<!-- 제목으로 검색 -->
	<select id="myRecipeName" parameterType="BoardSearchVO" resultType="BoardVO">
		select myRecipe_name_kor title, u.user_id id, myRecipe_number number
		from myrecipe m join `user` u 
		on m.user_number = u.user_number
		where myRecipe_name_kor like concat('%', #{keyword}, '%')
	</select>
	
	<select id="clientName" parameterType="BoardSearchVO" resultType="BoardVO">
		select board_title title , u.user_id id, board_number number
		from client_board cb join `user` u 
		on cb.user_number = u.user_number
		where board_title like concat('%', #{keyword}, '%')
	</select>
	
	<!-- 아이디로 검색 -->
	<select id="myRecipeId" parameterType="BoardSearchVO" resultType="BoardVO">
		select myRecipe_name_kor title, u.user_id id, myRecipe_number number
		from myrecipe m join `user` u 
		on m.user_number = u.user_number
		where u.user_id like concat('%', #{keyword}, '%')
	</select>
	
	<select id="clientId" parameterType="BoardSearchVO" resultType="BoardVO">
		select board_title title , u.user_id id, board_number number
		from client_board cb join `user` u 
		on cb.user_number = u.user_number
		where u.user_id like concat('%', #{keyword}, '%')
	</select>

        <!-- 글 삭제 -->
	<delete id="myRecipeDel" parameterType="MyRecipeDTO">
		delete from myrecipe
		where myRecipe_number= #{myRecipeNumber}
	</delete>
	
	<delete id="fileDel" parameterType="FileDTO">
		delete from file
		where myRecipe_number = #{myRecipeNumber}
	</delete>

	<delete id="pmBridgeDel" parameterType="PmBridgeDTO">
		delete from pmbridge
		where myRecipe_number = #{myRecipeNumber}
	</delete>
	
	<delete id="clientDel" parameterType="ClientBoardDTO">
		delete from client_board
		where board_number= #{boardNumber}
	</delete>

```

</div>
</details>

#### 📸 view
<details>
<summary>Image</summary>
<div markdown="1">

![image](https://github.com/jung-so-e/sulzip/assets/126244834/2fbfcf90-5bd6-49b9-859c-f04843a1af13)


</div>
</details>
