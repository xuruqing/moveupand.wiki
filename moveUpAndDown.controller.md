package com.awcloud.bss.productOrderAndRankingList.web;

import java.util.Map;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RestController;

import com.awcloud.bss.common.PageModel;
import com.awcloud.bss.productOrderAndRankingList.dto.POrderNum;
import com.awcloud.bss.productOrderAndRankingList.dto.PRanking;
import com.awcloud.bss.productOrderAndRankingList.dto.PRankingDetail;
import com.awcloud.bss.productOrderAndRankingList.service.ProductOrderService;
import com.awcloud.bss.resourceAuthManager.bean.Response;
import com.awcloud.bss.template.service.SysParamService;
import com.awcloud.bss.utils.ResponseMsgEnum;

import io.swagger.annotations.ApiOperation;

@RestController
@RequestMapping(value = "/v1/productOrdering")
public class productOrderController {
	
	@Autowired
	private ProductOrderService productOrderService;
	@Autowired
    private SysParamService sysParamServiceImpl;
	
	@ApiOperation(value="展示商品排序列表，以及对其模糊搜索,入参params为pageNum(int),pageSize(int),searchValue(String),categId(String)")
	@RequestMapping(value="/findAll",method=RequestMethod.POST)
	public Response findAll(@RequestBody Map<String,Object> params){
		PageModel<POrderNum> pOrderNumPageModel;
        try {
        	pOrderNumPageModel = productOrderService.findAll(params);
        } catch (Exception e) {
            e.printStackTrace();
            return Response.fail(ResponseMsgEnum.SYSTEMERR.getCode(), ResponseMsgEnum.SYSTEMERR.getMsg());
        }
        return Response.ok(pOrderNumPageModel);
	}
	
	@ApiOperation(value="将某条商品数据置顶或者置底,入参包括，要移动的一个productId,置顶置底的状态state(int类型，1代表置顶，0代表置底)，这两个参数")
	@RequestMapping(value="/productToppingAndUndering",method=RequestMethod.POST)
	public Response productToppingAndUndering(@RequestBody Map<String,Object> params) throws Exception{
		return productOrderService.productToppingAndUndering(params);
	}
	
	@ApiOperation(value="将某条商品数据上移或者下移,入参包括，要移动的一个或者多个productId集合,上移下移的状态state(int类型，1代表上移，0代表下移)，这两个参数")
	@RequestMapping(value="/productMoveUpAndDown",method=RequestMethod.POST)
	public Response productMoveUpAndDown(@RequestBody Map<String,Object> params) throws Exception{
		return productOrderService.productMoveUpAndDown(params);
	}
	
	@ApiOperation(value="编辑序号")
	@RequestMapping(value="/updateNo",method=RequestMethod.POST)
	public Response updateNo(@RequestBody Map<String,Object> params) throws Exception{
		return productOrderService.updateNo(params);
	}
	
	
	
	
	
	
	@ApiOperation(value="展示全部排行的商品，并且按照商品名称模糊搜索，可选择分页，入参params为pageNum(int),pageSize(int),searchValue(String)"
			+ "type(int)营销类型(0代表热销，1代表新品，2代表推荐)")
	@RequestMapping(value="/getAllProduct",method=RequestMethod.POST)
	public Response getAllProduct(@RequestBody Map<String,Object> params) throws Exception{
		PageModel<PRanking> pOrderNumPageModel;
        try {
        	pOrderNumPageModel = productOrderService.getAllProduct(params);
        } catch (Exception e) {
            e.printStackTrace();
            return Response.fail(ResponseMsgEnum.SYSTEMERR.getCode(), ResponseMsgEnum.SYSTEMERR.getMsg());
        }
        return Response.ok(pOrderNumPageModel);
	}
	
	@ApiOperation(value="将全部商品数据中的某些条添加到排行榜,入参包括要移动的一个或者多个productId集合,要加入的排行榜类型state(int类型，0代表热销，1代表新品，2代表推荐)")
	@RequestMapping(value="/setProductRanking",method=RequestMethod.POST)
	public Response setProductRanking(@RequestBody Map<String,Object> params) throws Exception{
		String username = sysParamServiceImpl.getCurrentUserId();
		return productOrderService.setProductRanking(username,params);
	}
	
	
	@ApiOperation(value="将某些商品数据从排行榜移除,入参包括要移动的一个或者多个id集合")
	@RequestMapping(value="/removeProductRanking",method=RequestMethod.POST)
	public Response removeProductRanking(@RequestBody Map<String,Object> params) throws Exception{
		String username = sysParamServiceImpl.getCurrentUserId();
		return productOrderService.removeProductRanking(username,params);
	}
	
	
	@ApiOperation(value="展示排行榜的数据，可选择分页，入参有，type(int)营销类型(0代表热销，1代表新品，2代表推荐)")
	@RequestMapping(value="/getRankingByType",method=RequestMethod.POST)
	public Response getRankingByType(@RequestBody Map<String,Object> params) throws Exception{
		PageModel<PRankingDetail> pOrderNumPageModel;
        try {
        	pOrderNumPageModel = productOrderService.getRankingByType(params);
        } catch (Exception e) {
            e.printStackTrace();
            return Response.fail(ResponseMsgEnum.SYSTEMERR.getCode(), ResponseMsgEnum.SYSTEMERR.getMsg());
        }
        return Response.ok(pOrderNumPageModel);
	}
	
	@ApiOperation(value="将某些排行商品上移或者下移,入参包括，要移动的一个或者多个productIds集合,上移下移的状态state(int类型，1代表上移，0代表下移),还有就是需要移动哪个类型的数据type(int)，这三个参数")
	@RequestMapping(value="/rankingMoveUpAndDown",method=RequestMethod.POST)
	public Response rankingMoveUpAndDown(@RequestBody Map<String,Object> params) throws Exception{
		return productOrderService.rankingMoveUpAndDown(params);
	}
}
