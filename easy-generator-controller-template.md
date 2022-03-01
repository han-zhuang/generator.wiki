简单的控制层模板

package ${package.Controller};

import ${package.Entity}.${entity};
import ${package.Service}.${table.serviceName};

import com.baomidou.mybatisplus.core.conditions.query.QueryWrapper;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;

import org.apache.servicecomb.provider.rest.common.RestSchema;

#if(${swagger})
import io.swagger.annotations.ApiOperation;

#end
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.stereotype.Controller;

#if(${superControllerClassPackage})
import ${superControllerClassPackage};

#end
import java.util.List;

/**
 * $!{table.comment} 控制层
 *
 * @author ${author}
 * @since ${date}
 */
@Controller
@RestSchema(schemaId = "${table.entityPath}")
@RequestMapping("#if(${package.ModuleName})/${package.ModuleName}#end/#if(${controllerMappingHyphenStyle})${controllerMappingHyphen}#else${table.entityPath}#end")
#if(${kotlin})
class ${table.controllerName}#if(${superControllerClass}) : ${superControllerClass}()#end
#else
#if(${superControllerClass})
public class ${table.controllerName} extends ${superControllerClass} {
#else
public class ${table.controllerName} {
#end
    @Autowired
    private ${table.serviceName} ${table.serviceName.substring(0,1).toLowerCase()}${table.serviceName.substring(1)};

    @PostMapping("/page")
    #if(${swagger})
    @ApiOperation(value = "列表查询",notes = "page")
    #end
    public Page<${entity}> list(Page<${entity}> page, ${entity} ${entity.substring(0,1).toLowerCase()}${entity.substring(1)}){
        QueryWrapper<${entity}> queryWrapper = new QueryWrapper<>();
        #foreach(${field} in ${table.fields})
        queryWrapper.eq(${entity.substring(0,1).toLowerCase()}${entity.substring(1)}.get${field.capitalName}() != null, "${field.name}", ${entity.substring(0,1).toLowerCase()}${entity.substring(1)}.get${field.capitalName}());
        #end
        return ${table.serviceName.substring(0,1).toLowerCase()}${table.serviceName.substring(1)}.page(page, queryWrapper);
    }

    @GetMapping("/getById")
    #if(${swagger})
    @ApiOperation(value = "查询",notes = "getById")
    #end
    public ${entity} getById(String id){
        return ${table.serviceName.substring(0,1).toLowerCase()}${table.serviceName.substring(1)}.getById(id);
    }

    @PostMapping("/save")
    #if(${swagger})
    @ApiOperation(value = "保存",notes = "save")
    #end
    public void save(${entity} $entity.substring(0,1).toLowerCase()$entity.substring(1)){
        ${table.serviceName.substring(0,1).toLowerCase()}${table.serviceName.substring(1)}.save($entity.substring(0,1).toLowerCase()$entity.substring(1));
    }

    @PutMapping("/updateById")
    #if(${swagger})
    @ApiOperation(value = "更新",notes = "updateById")
    #end
    public void updateById(${entity} $entity.substring(0,1).toLowerCase()$entity.substring(1)){
        ${table.serviceName.substring(0,1).toLowerCase()}${table.serviceName.substring(1)}.updateById($entity.substring(0,1).toLowerCase()$entity.substring(1));
    }

    @DeleteMapping("/removeByIds")
    #if(${swagger})
    @ApiOperation(value = "删除",notes = "removeByIds")
    #end
    public void removeByIds(List<String> ids){
        ${table.serviceName.substring(0,1).toLowerCase()}${table.serviceName.substring(1)}.removeByIds(ids);
    }
}
#end
