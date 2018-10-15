<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.awcloud.bss.productOrderAndRankingList.dao.ProductOrderMapper">
    <resultMap id="BaseResultMap" type="com.awcloud.bss.productOrderAndRankingList.dto.POrderNum">
        <result column="product_id" jdbcType="VARCHAR" property="productId"/>
        <result column="order_num" jdbcType="VARCHAR" property="orderNum"/>
        <result column="pic_path" jdbcType="VARCHAR" property="logo"/>
        <result column="proName" jdbcType="VARCHAR" property="productName"/>
        <result column="categName" jdbcType="VARCHAR" property="categName"/>
        <result column="categ_id" jdbcType="VARCHAR" property="categId"/>
        <result column="state" jdbcType="CHAR" property="state"/>
        <result column="update_time" jdbcType="TIMESTAMP" property="updateTime"/>
        <result column="ver" jdbcType="VARCHAR" property="version"/>
        <result column="DICT_NAME" jdbcType="VARCHAR" property="stateName"/>
    </resultMap>
    
    <select id="selectByExample" parameterType="java.util.Map" resultMap="BaseResultMap">
    	select pon.product_id,pon.order_num,pp.pic_path,pp.`name` as proName,pp.state,date_format(pp.update_time, '%Y-%m-%d %H:%i:%s') as update_time,tc.`name` as categName,pp.categ_id,ta.ver,sd.DICT_NAME
		from p_prodcut pp left JOIN p_order_num pon ON (pp.id=pon.product_id and pon.is_del=0)
		left JOIN tb_category tc ON (pp.categ_id=tc.id and tc.is_del=0) 
		left JOIN tb_app ta ON pp.app_id=ta.id
		left JOIN sys_dict sd ON (pp.state=sd.DICT_CODE and sd.DICT_TYPE="COMMODITYPRODUCT_S")
		WHERE
		pp.state='3'
		and
    	pp.categ_id=#{categId}
    	<if test="searchValue !=null">
    		and(
            	pon.product_id LIKE CONCAT('%',#{searchValue},'%')
            	or pon.order_num LIKE CONCAT('%',#{searchValue},'%')
            	or pp.pic_path LIKE CONCAT('%',#{searchValue},'%')
            	or pp.`name` LIKE CONCAT('%',#{searchValue},'%')
            	or date_format(pp.update_time, '%Y-%m-%d %H:%i:%s') LIKE CONCAT('%',#{searchValue},'%')
            	or tc.`name` LIKE CONCAT('%',#{searchValue},'%')
            	or ta.ver LIKE CONCAT('%',#{searchValue},'%')
            	or sd.DICT_NAME LIKE CONCAT('%',#{searchValue},'%')
            )
    	</if>
    	order by pon.order_num asc
    </select>
    
    
    <resultMap id="orderResultMap" type="com.awcloud.bss.productOrderAndRankingList.bean.POrderNumParam">
        <result column="order_num" jdbcType="INTEGER" property="orderNum"/>
        <result column="product_id" jdbcType="VARCHAR" property="productId"/>
        
    </resultMap>
    
    <select id="getOrderNumsU" resultMap="orderResultMap">
    	select product_id,order_num
    	from p_order_num
    	order by order_num desc
    </select>
    
    <update id="updateOrderNumThiss" parameterType="java.util.Map">
    	update p_order_num
    	set order_num=#{maxNum}
    	where
		product_id=#{productId}
    </update>
    
    
    
    
    <update id="updateAllNum">
     	update p_order_num
     	set order_num=order_num+1
    </update>
    
    <update id="updateOrderNumThis" parameterType="java.util.Map">
    	update p_order_num
    	set order_num=1
    	where
		product_id=#{productId}
    </update>
    
    
    
    
    
    <select id="getMoveOrderNumsThis" parameterType="java.util.Map" resultMap="orderResultMap">
    	select order_num,product_id
		from p_order_num
    	where product_id=#{productId}
    	and is_del=0
    	and categ_id=#{categId}
    </select>
    
    <select id="getMoveOrderNumsAll" resultMap="orderResultMap">
    	select n.order_num,n.product_id
		from p_order_num n right JOIN p_prodcut p ON (n.product_id=p.id AND p.state='3')
    	where
    	n.is_del=0
    	and n.categ_id=#{categId}
    	order by n.order_num asc
    </select>
    
    <update id="updateMoveOrderNumThis" parameterType="java.util.Map">
    	update p_order_num
    	set order_num=#{orderNum}
    	where product_id=#{productIdthis}
    	and is_del=0
    	and categ_id=#{categId}
    </update>
    
    <update id="updateMoveOrderNum" parameterType="java.util.Map">
    	update p_order_num
    	set order_num=#{orderNumthis}
    	where product_id=#{productId}
    	and is_del=0
    	and categ_id=#{categId}
    </update>
    
    
    
    <update id="updateNo" parameterType="java.util.Map">
    	update p_order_num
    	set order_num=#{No}
    	where product_id=#{productId}
    </update>
    
    
    
    <resultMap id="RankingResultMap" type="com.awcloud.bss.productOrderAndRankingList.dto.PRanking">
    	<result column="id" jdbcType="VARCHAR" property="productId"/>
        <result column="pic_path" jdbcType="VARCHAR" property="logo"/>
        <result column="name" jdbcType="VARCHAR" property="productName"/>
        <result column="author" jdbcType="VARCHAR" property="author"/>
    </resultMap>
    
    <select id="selectAllByName" resultMap="RankingResultMap" parameterType="java.util.Map">
    	select pp.id,pp.name,pp.pic_path,ta.author
		from p_prodcut pp left join tb_app ta on pp.app_id=ta.id
		where not EXISTS (select 1 from p_busines_order where type=#{type} and product_id = pp.id and is_del=0)
		and pp.state='3'
    	<if test="searchValue !=null">
    		and(
            	pp.`name` LIKE CONCAT('%',#{searchValue},'%')
            )
    	</if>
    </select>
    
    <select id="getRankingBiggestNo" resultType="java.lang.Integer" parameterType="java.lang.String">
    	select order_num
    	from p_busines_order
    	order by order_num desc
    	limit 0,1
    </select>
    
    
    <resultMap id="RankingDetailResultMap" type="com.awcloud.bss.productOrderAndRankingList.dto.PRankingDetail">
    	<result column="id" jdbcType="VARCHAR" property="id"/>
        <result column="product_id" jdbcType="VARCHAR" property="productId"/>
        <result column="order_num" jdbcType="INTEGER" property="orderNum"/>
        <result column="is_use" jdbcType="INTEGER" property="isUse"/>
        <result column="type" jdbcType="INTEGER" property="type"/>
        <result column="create_time" jdbcType="TIMESTAMP" property="createTime"/>
        <result column="create_user" jdbcType="VARCHAR" property="createUser"/>
        <result column="update_time" jdbcType="TIMESTAMP" property="updateTime"/>
        <result column="update_user" jdbcType="VARCHAR" property="updateUser"/>
        <result column="is_del" jdbcType="INTEGER" property="isDel"/>
        <result column="name" jdbcType="VARCHAR" property="productName"/>
        <result column="pic_path" jdbcType="VARCHAR" property="logo"/>
        <result column="author" jdbcType="VARCHAR" property="author"/>
    </resultMap>
    <select id="getRankingId" resultMap="RankingDetailResultMap">
    	select * from p_busines_order
    </select>
    
    <insert id="insertRanking" parameterType="java.util.Map">
    	insert into p_busines_order
    	(id,product_id,order_num,is_use,type,create_time,create_user,update_time,update_user,is_del)
    	values(
    		#{id},
    		#{productId},
    		#{orderNum},
    		1,
    		#{type},
    		#{createTime},
    		#{createUser},
    		#{updateTime},
    		#{updateUser},
    		0
    	)
    </insert>
    
    
    <update id="removeProductRanking" parameterType="java.util.Map">
    	update p_busines_order
    	set is_del=1,
    	update_time=#{updateTime},
    	update_user=#{updateUser}
    	where id=#{id}
    </update>
    
    <select id="getRankingByType" parameterType="java.util.Map" resultMap="RankingDetailResultMap">
    	select b.*,pp.`name`,pp.pic_path,ta.author
    	from p_busines_order b LEFT JOIN p_prodcut pp ON (b.product_id=pp.id and pp.state='3')
    	LEFT JOIN tb_app ta ON pp.app_id=ta.id
    	where b.type=#{type}
    	and b.is_del=0
    	order by b.order_num asc
    </select>
    
    
    <select id="getMoveOrderNumsThisR" parameterType="java.util.Map" resultMap="orderResultMap">
    	select order_num,product_id
    	from p_busines_order
    	where product_id=#{productId}
    	and type=#{type}
    	and is_del=0
    </select>
    
    <select id="getMoveOrderNumsAllR" resultMap="orderResultMap" parameterType="java.lang.Integer">
    	select order_num,product_id
    	from p_busines_order
    	where
    	type=#{type}
    	and
    	is_del=0
    	order by order_num asc
    </select>
    
    <update id="updateMoveOrderNumThisR" parameterType="java.util.Map">
    	update p_busines_order
    	set order_num=#{orderNum}
    	where product_id=#{productIdthis}
    	and type=#{type}
    	and is_del=0
    </update>
    
    <update id="updateMoveOrderNumR" parameterType="java.util.Map">
    	update p_busines_order
    	set order_num=#{orderNumthis}
    	where product_id=#{productId}
    	and type=#{type}
    	and is_del=0
    </update>
</mapper>