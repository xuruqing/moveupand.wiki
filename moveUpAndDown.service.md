package com.awcloud.bss.productOrderAndRankingList.service.Impl;

import java.util.ArrayList;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.awcloud.bss.common.PageModel;
import com.awcloud.bss.productOrderAndRankingList.bean.POrderNumParam;
import com.awcloud.bss.productOrderAndRankingList.dao.ProductOrderMapper;
import com.awcloud.bss.productOrderAndRankingList.dto.POrderNum;
import com.awcloud.bss.productOrderAndRankingList.dto.PRanking;
import com.awcloud.bss.productOrderAndRankingList.dto.PRankingDetail;
import com.awcloud.bss.productOrderAndRankingList.service.ProductOrderService;
import com.awcloud.bss.resourceAuthManager.bean.Response;
import com.awcloud.bss.utils.ResponseMsgEnum;
import com.awcloud.common.util.IDUtil;
import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;

@Service
@Transactional
public class ProductOrderServiceImpl implements ProductOrderService {
    @Autowired
    private ProductOrderMapper productOrderMapper;
	@Override
	public PageModel<POrderNum> findAll(Map<String, Object> params) throws Exception {
		Integer totalPage = 0;
        Integer pageNum = 0;
        Integer pageSize = 0;
        String searchValue = null;
        String categId = null;
        if(params.get("pageNum")!=null){
        	pageNum=Integer.valueOf(params.get("pageNum").toString());
        }
        if(params.get("pageSize")!=null){
        	pageSize=Integer.valueOf(params.get("pageSize").toString());
        }
        if(params.get("searchValue")!=null)
        {
        	searchValue=String.valueOf(params.get("searchValue"));
        }
        if(params.get("categId")!=null)
        {
        	categId=String.valueOf(params.get("categId"));
        }
        
        //分页
        PageHelper.startPage(pageNum, pageSize);
        
        params.put("searchValue", searchValue);
        params.put("categId", categId);
        List<POrderNum> list = productOrderMapper.selectByExample(params);
        
        //取出总条数
        PageInfo<POrderNum> page = new PageInfo<>(list);
        if ((Long) page.getTotal() != null) {
            totalPage = page.getPages();
        }
        //封装结果集
        PageModel<POrderNum> pageModel = new PageModel<>();
        pageModel.setTotal(page.getTotal());
        pageModel.setRows(list);
        pageModel.setTotalPage(totalPage);
        pageModel.setPageNum(pageNum);
        pageModel.setPageSize(pageSize);
        return pageModel;
	}
	
	
	@Override
	public Response productToppingAndUndering(Map<String, Object> params) {
		String productId=String.valueOf(params.get("productId"));
		Integer state = Integer.valueOf(String.valueOf(params.get("state")));
		int max = 0;
		Map<String,Object> param=new HashMap<String,Object>();
		param.put("productId", productId);
		
		if(state==1){//置顶
			productOrderMapper.updateAllNum();
			productOrderMapper.updateOrderNumThis(param);
			return Response.ok();
		}
		else{//置底
			List<POrderNumParam> orderNumList=productOrderMapper.getOrderNumsU();
			if(null!=orderNumList&&orderNumList.size()>0){
				POrderNumParam maxbean=orderNumList.get(0);
				max = maxbean.getOrderNum();
			}
			param.put("maxNum",max+1);
			productOrderMapper.updateOrderNumThiss(param);
			return Response.ok();
		}
	}


	@SuppressWarnings("unchecked")
	@Override
	public Response productMoveUpAndDown(Map<String, Object> params) {
		List<String> productIds=(List<String>) params.get("productIds");
		Integer state=Integer.valueOf(String.valueOf(params.get("state")));
		String categId=String.valueOf(params.get("categId"));
		if(state==1){//上移
			List<POrderNumParam> orderNumsthis=new ArrayList<POrderNumParam>();
			for(String productId:productIds){
				params.put("productId", productId);
				params.put("categId", categId);
				POrderNumParam orderNumsthisbean=productOrderMapper.getMoveOrderNumsThis(params);
				orderNumsthis.add(orderNumsthisbean);
			}
			
			for(int i=0;i<(orderNumsthis.size());i++){
				List<POrderNumParam> orderNumsAll=productOrderMapper.getMoveOrderNumsAll(categId);
				for(int n=0;n<(orderNumsAll.size());n++)
				{
					if(orderNumsthis.get(i).getProductId().equals(orderNumsAll.get(n).getProductId()))
					{
						if(n==0)
						{
							return Response.build(ResponseMsgEnum.FAIL.getCode(), "不能上移第一个商品");
						}
						Map<String,Object> moveParams=new HashMap<String,Object>();
						moveParams.put("productIdthis", orderNumsthis.get(i).getProductId());
						moveParams.put("orderNumthis", orderNumsthis.get(i).getOrderNum());
						moveParams.put("productId", orderNumsAll.get(n-1).getProductId());
						moveParams.put("orderNum", orderNumsAll.get(n-1).getOrderNum());
						moveParams.put("categId", categId);
						productOrderMapper.updateMoveOrderNumThis(moveParams);
						productOrderMapper.updateMoveOrderNum(moveParams);
					}
				}
				
			}
			return Response.ok();
		}
		else{//下移
			List<POrderNumParam> orderNumsthis=new ArrayList<POrderNumParam>();
			for(String productId:productIds){
				params.put("productId", productId);
				params.put("categId", categId);
				POrderNumParam orderNumsthisbean=productOrderMapper.getMoveOrderNumsThis(params);
				orderNumsthis.add(orderNumsthisbean);
			}
			for(int i=(orderNumsthis.size()-1);i>=0;i--){
				List<POrderNumParam> orderNumsAll=productOrderMapper.getMoveOrderNumsAll(categId);
				for(int n=(orderNumsAll.size()-1);n>=0;n--)
				{
					if(orderNumsthis.get(i).getProductId().equals(orderNumsAll.get(n).getProductId()))
					{
						if(n==orderNumsAll.size()-1)
						{
							return Response.build(ResponseMsgEnum.FAIL.getCode(), "不能下移最后一个商品");
						}
						Map<String,Object> moveParams=new HashMap<String,Object>();
						moveParams.put("productIdthis", orderNumsthis.get(i).getProductId());
						moveParams.put("orderNumthis", orderNumsthis.get(i).getOrderNum());
						moveParams.put("productId", orderNumsAll.get(n+1).getProductId());
						moveParams.put("orderNum", orderNumsAll.get(n+1).getOrderNum());
						moveParams.put("categId", categId);
						productOrderMapper.updateMoveOrderNum(moveParams);
						productOrderMapper.updateMoveOrderNumThis(moveParams);
					}
				}
				
			}
			return Response.ok();
		}
	}

	@Override
	public Response updateNo(Map<String, Object> params) {
		Integer No=Integer.valueOf(String.valueOf(params.get("No")));
		String productId=String.valueOf(params.get("productId"));
		params.put("No", No);
		params.put("productId", productId);
		productOrderMapper.updateNo(params);
		return Response.ok();
	}
	

	@Override
	public PageModel<PRanking> getAllProduct(Map<String, Object> params) {
		Integer totalPage = 0;
        Integer pageNum = 0;
        Integer pageSize = 0;
        String searchValue = null;
        if(params.get("pageNum")!=null){
        	pageNum=Integer.valueOf(params.get("pageNum").toString());
        }
        if(params.get("pageSize")!=null){
        	pageSize=Integer.valueOf(params.get("pageSize").toString());
        }
        if(params.get("searchValue")!=null)
        {
        	searchValue=String.valueOf(params.get("searchValue"));
        }
        
        //分页
        PageHelper.startPage(pageNum, pageSize);
        
        Integer type=Integer.valueOf(String.valueOf(params.get("type")));
        params.put("searchValue", searchValue);
        params.put("type", type);
        List<PRanking> list=new ArrayList<PRanking>();
        list = productOrderMapper.selectAllByName(params);
        
        
        //取出总条数
        PageInfo<PRanking> page = new PageInfo<>(list);
        if ((Long) page.getTotal() != null) {
            totalPage = page.getPages();
        }
        //封装结果集
        PageModel<PRanking> pageModel = new PageModel<>();
        pageModel.setTotal(page.getTotal());
        pageModel.setRows(list);
        pageModel.setTotalPage(totalPage);
        pageModel.setPageNum(pageNum);
        pageModel.setPageSize(pageSize);
        return pageModel;
	}


	@SuppressWarnings("unchecked")
	@Override
	public Response setProductRanking(String username,Map<String, Object> params) {
		List<String> productIds=(List<String>) params.get("productIds");
		Integer state = Integer.valueOf(String.valueOf(params.get("state")));
		Date date=new Date();
		
		for(int i=0;i<productIds.size();i++)
		{
			List<PRankingDetail> m=productOrderMapper.getRankingId();
			if(m==null){
				String productId=productIds.get(i);
				params.put("id", IDUtil.genUUID());
				params.put("productId",productId);
				params.put("orderNum", 1);
				params.put("type", state);
				params.put("createUser", username);
				params.put("updateUser", username);
				params.put("createTime", date);
				params.put("updateTime", date);
			}else{
				String productId=productIds.get(i);
				int n=productOrderMapper.getRankingBiggestNo(productId);
				params.put("id", IDUtil.genUUID());
				params.put("productId", productId);
				params.put("orderNum", n+1);
				params.put("type", state);
				params.put("createUser", username);
				params.put("updateUser", username);
				params.put("createTime", date);
				params.put("updateTime", date);
			}
			productOrderMapper.insertRanking(params);
		}
		return Response.ok();
	}


	@SuppressWarnings("unchecked")
	@Override
	public Response removeProductRanking(String username, Map<String, Object> params) {
		List<String> ids=(List<String>) params.get("ids");
		Date date=new Date();
		for(String id:ids){
			params.put("updateTime", date);
			params.put("updateUser", username);
			params.put("id", id);
			productOrderMapper.removeProductRanking(params);
		}
		return Response.ok();
	}


	@Override
	public PageModel<PRankingDetail> getRankingByType(Map<String, Object> params) {
		Integer totalPage = 0;
        Integer pageNum = 0;
        Integer pageSize = 0;
        if(params.get("pageNum")!=null){
        	pageNum=Integer.valueOf(params.get("pageNum").toString());
        }
        if(params.get("pageSize")!=null){
        	pageSize=Integer.valueOf(params.get("pageSize").toString());
        }
        //分页
        PageHelper.startPage(pageNum, pageSize);
        
        List<PRankingDetail> list=new ArrayList<PRankingDetail>();
        Integer type=Integer.valueOf(String.valueOf(params.get("type")));
        params.put("type", type);
        list = productOrderMapper.getRankingByType(params);
        
        
        //取出总条数
        PageInfo<PRankingDetail> page = new PageInfo<>(list);
        if ((Long) page.getTotal() != null) {
            totalPage = page.getPages();
        }
        //封装结果集
        PageModel<PRankingDetail> pageModel = new PageModel<>();
        pageModel.setTotal(page.getTotal());
        pageModel.setRows(list);
        pageModel.setTotalPage(totalPage);
        pageModel.setPageNum(pageNum);
        pageModel.setPageSize(pageSize);
        return pageModel;
	}


	@SuppressWarnings("unchecked")
	@Override
	public Response rankingMoveUpAndDown(Map<String, Object> params) {
		List<String> productIds=(List<String>) params.get("productIds");
		Integer state=Integer.valueOf(String.valueOf(params.get("state")));
		Integer type=Integer.valueOf(String.valueOf(params.get("type")));
		Map<String,Object> thisparam=new HashMap<String,Object>();
		if(state==1){//上移
			List<POrderNumParam> orderNumsthis=new ArrayList<POrderNumParam>();
			for(String productId:productIds){
				thisparam.put("productId", productId);
				thisparam.put("type", type);
				POrderNumParam orderNumsthisbean=productOrderMapper.getMoveOrderNumsThisR(thisparam);
				orderNumsthis.add(orderNumsthisbean);
			}
			
			for(int i=0;i<(orderNumsthis.size());i++){
				List<POrderNumParam> orderNumsAll=productOrderMapper.getMoveOrderNumsAllR(type);
				for(int n=0;n<(orderNumsAll.size());n++)
				{
					if(orderNumsthis.get(i).getProductId().equals(orderNumsAll.get(n).getProductId()))
					{
						if(n==0)
						{
							return Response.build(ResponseMsgEnum.FAIL.getCode(), "不能上移第一个商品");
						}
						Map<String,Object> moveParams=new HashMap<String,Object>();
						moveParams.put("productIdthis", orderNumsthis.get(i).getProductId());
						moveParams.put("orderNumthis", orderNumsthis.get(i).getOrderNum());
						moveParams.put("productId", orderNumsAll.get(n-1).getProductId());
						moveParams.put("orderNum", orderNumsAll.get(n-1).getOrderNum());
						moveParams.put("type", type);
						productOrderMapper.updateMoveOrderNumThisR(moveParams);
						productOrderMapper.updateMoveOrderNumR(moveParams);
					}
				}
				
			}
			return Response.ok();
		}
		else{//下移
			List<POrderNumParam> orderNumsthis=new ArrayList<POrderNumParam>();
			for(String productId:productIds){
				thisparam.put("productId", productId);
				thisparam.put("type", type);
				POrderNumParam orderNumsthisbean=productOrderMapper.getMoveOrderNumsThisR(thisparam);
				orderNumsthis.add(orderNumsthisbean);
			}
			for(int i=(orderNumsthis.size()-1);i>=0;i--){
				List<POrderNumParam> orderNumsAll=productOrderMapper.getMoveOrderNumsAllR(type);
				for(int n=(orderNumsAll.size()-1);n>=0;n--)
				{
					if(orderNumsthis.get(i).getProductId().equals(orderNumsAll.get(n).getProductId()))
					{
						if(n==orderNumsAll.size()-1)
						{
							return Response.build(ResponseMsgEnum.FAIL.getCode(), "不能下移最后一个商品");
						}
						Map<String,Object> moveParams=new HashMap<String,Object>();
						moveParams.put("productIdthis", orderNumsthis.get(i).getProductId());
						moveParams.put("orderNumthis", orderNumsthis.get(i).getOrderNum());
						moveParams.put("productId", orderNumsAll.get(n+1).getProductId());
						moveParams.put("orderNum", orderNumsAll.get(n+1).getOrderNum());
						moveParams.put("type", type);
						productOrderMapper.updateMoveOrderNumR(moveParams);
						productOrderMapper.updateMoveOrderNumThisR(moveParams);
					}
				}
				
			}
			return Response.ok();
		}
	}
}
